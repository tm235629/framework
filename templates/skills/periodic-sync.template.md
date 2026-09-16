---
description: The periodic-sync orchestrator skeleton — the generalized form of MOT's mot-sync. Ingest raw inputs → per-thread/meeting summaries → port artifacts by placement rules → refresh per-entity overviews → two-audience roll-up + QA gate → to-dos → regenerate derived indexes (+ drift sweep). Parameterized by an inbox adapter, placement-rule set, sync schema, and cadence; every company value is a {company-slot} naming its manifest field.
references:
  - path: templates/skills/ingest-cleanup.template.md
    type: trigger
    note: The safe-janitor sub-skill this orchestrator invokes after each ingest pass (Step 1 cleanup, and the after-run cleanup).
  - path: templates/skills/meeting-ingest.template.md
    type: trigger
    note: The meeting-ingest sub-skill Step 5 hands off to when the transcription adapter yields recordings.
  - path: templates/skills/drift-fix.template.md
    type: related
    note: Step 7 runs the read-only drift SENSOR only; the gated drift ACTUATOR is the separate drift-fix skill — never auto-fixed inside the sync.
  - path: templates/skills/contact-select.template.md
    type: trigger
    note: The optional Step 8 outreach cadence hands off to this shortlist sub-skill (guarded on contact_register.enabled).
  - path: templates/skills/outreach-draft.template.md
    type: trigger
    note: The optional Step 8 outreach cadence hands off to this drafting sub-skill for accepted shortlist picks.
  - path: tooling/config.schema.json
    type: standard
    note: Every {company-slot} below binds to a field of this manifest schema (input_adapters, taxonomy, vocab, frontmatter_schema, cadence, scan_roots, entity_registry).
status: current
context: framework-architecture
tags: [framework-meta]
node_kind: topic
---

# Periodic-Sync Orchestrator — template

> **Mechanism only.** Every `{slot}` names a `manifest.json` field (see `skills/README.md` slot table)
> or an instance Standard. The skill body is thin procedure; substance lives in the cited Standards.
> This generalizes MOT's `mot-sync` — keep the SHAPE, fill the values per instance.

## Preamble

You already have `{hub-file}` and `{state-file}` in context. Do **not** preload Standards or trackers —
each step reads them on demand. Honor the avoid-read convention for files flagged `{avoid-read-marker}`
(manifest `frontmatter_schema.avoid_read_marker`): prefer `{state-file}` or the named extractor; full-read
only when the extractor doesn't surface what you need, or the user explicitly asks.

Scope trigger *(instance-named)*: the sync verbs for this instance — e.g. "periodic sync", "process
inputs", "weekly sync", "run sync". Human companion doc: `{sync-process-doc}`.

## Cadence & modes — light (incremental) vs finalize (publish)

Run against the **rolling-prep model** from `{cadence}` (manifest `cadence.model`): the previous period's
published roll-up is **frozen**; the next period's folder holds an in-prep draft that accumulates through
the period. Pick the mode from context — a mid-period run with a small window is **light**; the
`{cadence.publish_day}` cadence run (or an explicit "finalize"/"publish") is **finalize**.

**Light mode (the always-on subset):** Steps 1–3, then fold material developments into the ongoing-period
**draft** (keep both audiences — see Step 4), run the ingest-cleanup sub-skill on the window just
processed, run the read-only **drift sensor** (Step 7), and regenerate `{state-file}` + the derived data
layer + catalogs. **Skip** the PDF render and the QA gate (finalize-only). Do **not** edit the frozen
published roll-up; do **not** run the index publish-commit mid-period.

**Finalize mode (`{cadence.publish_day}`):** promote the draft to published — build the full roll-up for
**both** audiences, run the QA gate (Step 4b), render the PDF, circulate, then run the publish-commit.

The numbered steps are the **finalize** pipeline; light mode is the subset above.

---

## Step 1 — Ingest → per-thread/meeting summaries

Adapter-driven; the `{email-adapter}` (manifest `input_adapters.email`) supplies location, filename
grammar, and junk patterns. Above the adapter seam this step is source-agnostic.

- Read `{state-file}` for the last-processed date. If it is stale (> threshold past `generated_at`), run
  `{state-tool}` first to refresh.
- Scan `{email-adapter.location}` for new inputs after that date, parsing `{email-adapter.body_formats}`
  by `{email-adapter.body_filename_grammar}`.
- **Boundary re-scan (mandatory for a flat-export adapter):** re-scan the previous batch's last calendar
  day — start the scan from `last_processed_date` **inclusive** — to catch same-day-seam misses. *(A
  proper `mail_api` adapter with monotonic cursors does not need this shim; it is a flat-export fallback.)*
- **Late-reply check:** a status-changing message can land on an already-summarised thread that filename
  reconciliation won't catch. For every thread in the window, confirm the summary's newest cited message
  is not older than the newest matching source timestamp; if a later reply exists, fold it in and move the
  filename date forward.
- Group by conversation thread (normalize subjects per the adapter's reply/forward-prefix + ticket rules).
- **Digest pre-pass (mandatory):** run `{digest-tool}` over the window first — markup-stripped, quote-unrolled,
  **one digest per conversation**, with messages that exist only inside a quoted chain marked as such so they
  are visible to the reader; every downstream reader reads digests, never the raw items.
- Write/update per-thread summaries in the adapter's summary location.

**Frontmatter on every summary (required).** Each `.md` begins with `{required-fields}` frontmatter:

```yaml
---
description: "<one-line gloss — partner + topic, terse>"
references:
  - path: {entity-overview-path}        # per project this thread is about; type from {edge-vocab}
    type: references
  # zero entries is OK for generic admin input
---
```

Resolve `{entity-overview-path}` against the instance's project index — use the indexer/glob, never
hand-author a non-existent path. Optional decision fields (`decision_type`, `decision_value`,
`decision_date`, `contacts`) are filled **only at processing time from what the source explicitly says**;
omit entirely when ambiguous (no "unclear" noise). These feed the derived data layer — a missing field
beats a wrong one.

**Event-advertisement gate.** Expo / conference / booth-offer inputs are summarised like any thread but
do **not** spawn a calendar event or action item unless an own-company confirmation to attend exists
(per `{sync-schema}` events rule). The standing default is "not participating".

## Step 2 — Port artifacts by placement rules

Identify meaningful artifacts (documents, CAD, archives, significant images). Skip adapter junk
(`{email-adapter.junk_patterns}`), zero-byte placeholders, sub-threshold signature images, and duplicates
already ported.

**Placement is governed by `{placement-rules}`** (the instance's placement Standard, which cites
`taxonomy.project_tiers` + `taxonomy.subfolder_convention`). Routing logic, all from the manifest:

- **Tier by entity type, not document type:** customers → the customer `{entity-tier}`; suppliers + internal
  R&D → the supplier `{entity-tier}`; signed-MOU co-dev → the collaboration `{entity-tier}`; post-sale
  records → the sales tier; terminated relationships → `{archive-tier}`.
- **Location ≠ owner:** supplier-built customer equipment is **supplier-centric** — it lives under the
  supplier folder; the customer folder holds only customer-supplied artifacts. Ownership is a
  `type: customer` `references` edge, not a folder move.
- **Purpose-named subfolders only:** port directly into `{subfolder-convention}` destinations. No raw
  landing-zone folder.

**Pre-flight checks before proposing any destination** (all read from the manifest/index):
1. **Existing-folder check** — glob the `{entity-tiers}` for the partner; if a folder exists, use it —
   never create a second folder for one company.
2. **Spelling-variant check** — scan the project index for near-spellings; route to the canonical folder,
   flag the variant.
3. **Multi-entity check** — if the input references more than one project, port to the primary destination
   and flag the cross-reference.
4. **Tier-conflict check** — if the company appears in multiple tiers, route by the default and flag the
   conflict.

**Porting flow (act-and-flag — autonomy tier 2: do it, announce the moves):** copy each artifact to its
rule-determined destination (originals stay in the raw archive); where the rules give a clear answer, just
do it. For genuinely ambiguous items pick the best reasonable destination, port, and flag. Stop to ask only
when no reasonable default exists. After porting, report a table (artifact + source + final path + rule
cited, flagged items at the top) and refresh catalogs with `{walker-tool}` (write mode).

## Step 3 — Refresh per-entity overviews

- Read `{quality-standard}` + `{style-standard}` before editing any entity `Overview`.
- **Mechanical touch first, writers only where needed.** Run `{deltas-collector}` in last-activity-touch mode:
  it refreshes each entity's last-activity line idempotently and additively (prepend the newest delta with its
  date and source, keep the prior content behind a `Prior:` marker — never overwrite a writer's history), and
  labels every entity in the digest **writer needed** (a material delta kind — order, agreement, decision,
  quotation, milestone, issue, proposal, shipment, payment; a specification fact counts on the top entity tiers
  — or a top-tier entity) or **not needed**. Dispatch an Overview writer only for the needed set; the
  not-needed set is covered by the mechanical line alone, and both counts are reported per run.
- For each input in the needed set, identify the affected project(s) from the project index.
- Update the entity `Overview` per the quality Standard (concrete data, source citations, current-state
  upkeep). Respect its TL;DR head — update the `{tldr-keys}` bullets when status, next milestone, last
  activity, or blockers change; keep the date-anchored key (`{tldr-keys}.date_anchored_key`) leading with
  an ISO date.
- Cite ported artifact paths from Step 2 when referencing documents.

## Step 4 — Roll-up (one circulated file, delta-first)

Read `{sync-schema}` (judgment rules only — everything mechanical is enforced by the lint) and the master
`{sync-template}` (the skeleton). Input = the **delta digest** produced by the delta collector for the
window (`{deltas-collector} --since <window start> --digest`) plus last period's published roll-up (frames
and pointers). Start from the **seeded draft** (last period's cells rewritten to the carry form by the seed
script), not from the template and not from a copy of last period.

Build **one** file in the period folder `{period-folder}`, per `{sync-schema}`:
- Category-first layout; each entity row = `**Name**<br>*descriptor*` · Status · Last engagement · Date.
- **Status cell** = one frame clause (the stable engagement definition) + 0–4 bullets that carry ONLY what is
  new in the window / changed / committed inside the next few weeks + an optional `full state: <period> report`
  pointer to the last report holding the complete state. Every bullet corresponds to a delta record.
  Provenance and internal-only remarks travel as HTML comments inside the cell (`<!-- src: … -->`,
  `<!-- internal: … -->`) — invisible in the rendered file and stripped by the PDF renderer.
- A row with no window source keeps the seeded carry form (`<frame> • unchanged since <date> — full state:
  <period> report`) or moves to the backlog. Repeating last period's bullet is a lint FAIL, not a style choice.
- No private/working file, no `>` action items (→ delta `action` seeds feed Step 6), no commitment-baseline
  rows (→ entity frontmatter), no `Source` column. **This is what the dashboard surfaces.**

Update the corresponding **timeline** doc(s) per `{distribution-standard}`, and **reconcile the events
file** (the dashboard calendar + `{state-file}` source) with this period's events table — add / re-date /
remove rows so it mirrors the roll-up's forward-looking events (ISO-dated, or `TBD` if confirmed-undated).

**Voice rules (instance memory; restate to keep the public roll-up shareable):** zero own-staff names in
public to-dos; "follow up / re-engage", never "chase"; write topic *state*, not meeting-meta (strip "set
in the <date> sync" wrappers — meeting analysis lives in the meeting summary, not the roll-up); top-level
priorities only in the direction section, workstream initiatives go in operations.

## Step 4b — Roll-up QA gate (finalize only; mandatory)

1. Render the draft to scratch (`node {pdf-tool} --draft <period> --out <scratch>/draft.pdf`), then
   `{sync-lint} "<draft>" --prev auto --pdf <scratch>/draft.pdf --strict` first (0 tokens): structure, taxonomy,
   cell contract, week-over-week repetition, provenance comments, visible file names, events mirror, sizes incl.
   the page count, to-do contract. The gate is pass / fail / unassessable and `--strict` exits non-zero for both
   fail and unassessable — every UNASSESSABLE is work, not green; `--allow-unassessable <check,…>` is the only
   bypass, for an input that genuinely cannot exist this run, never for a FAIL.
2. Judgment items only (classification, per-clause dating on the cells the lint flagged, direction dedup,
   carryover truth): in the main loop when it runs the strongest model in a fresh, small-context session
   (read budget = the draft + the lint report, ≤ 3 turns, fixes applied directly); otherwise ONE bounded
   verifier that applies its own fixes and returns structured residuals. No second recheck round, no
   residual-applier agent. Record the branch in the run-cost row.
3. Re-run the lint; publish only at 0 FAIL. Paste the lint's gate + carryover lines into the run summary.

## Step 5 — Meeting recordings

- Check `{transcription-adapter.recordings_location}` for new recordings after the last-recording date in
  `{state-file}`.
- If transcripts are missing, prompt for the `{transcription-adapter.backend}` pipeline (transcripts must
  pre-exist; the framework bundles this as a real prerequisite skill rather than an undocumented seam).
- Hand off to the **meeting-ingest sub-skill** to produce summaries; feed their insights into the entity
  overviews (Step 3) and the roll-up (Step 4).

## Step 6 — Period to-do list

### 6a — Propagate the board overlay (publish the previous period's edits)
If the instance runs a to-do board with a period-scoped overlay, fold its edits in before building the new
list. Read the plan (`{board-propagate-tool}`): **FINALIZE** resolved tasks fold into the *outgoing*
report as done-this-period lines under their owner (never strikethrough); **CARRY-OVER** open tasks seed
the new period; **DROPPED** deleted tasks are not carried. Apply FINALIZE to the previous period's to-do,
seed the new period from CARRY-OVER, then commit the overlay as published.

### 6b — Build the new period's to-do list
- Start from the carry-over set, then extract ALL *new* action items from the roll-up (`>` items), inputs,
  and meetings.
- Create/update `{period-folder}/<period> Action Items & To-Do`.
- Organize by person (from `{people-registry}`). Do **not** assign a name unless the source makes
  responsibility explicit; do **not** add priority tags — the team prioritizes. Never strikethrough.
- Include external/pending-responses and key-dates sections.

## Step 7 — Freshness / drift sweep (sensor only)

A batched audit so staleness is caught here, not mid-task. Standards: `{lifecycle-standard}` (how to mark)
+ `{context-registry}` (the confusable-workstream registry). Every fix here is autonomy **tier 1
(annotate)** or **tier 2 (announce moves)** — apply and report, don't stop to ask.

1. **Diff what changed** — content docs with mtime after the last-sync date are the candidates.
2. **Per changed/added content doc** (skip raw dumps): ensure it's in the folder catalog with a one-line
   summary; handle **supersession** of a same-`context` sibling (tier 1: set old doc
   `status: superseded`, add a `type: superseded_by` edge, banner, decision-log line, overwrite the
   context's current-position block; version chains move the predecessor to a sibling `_superseded/` — tier
   2, announce); fix any invalidated current-position block or "source of truth = X" pointer.
3. **Naming hygiene** — strip the adapter's export timestamp infix from newly-ported files; ensure the
   descriptor is meaningful (tier 2, announce renames).
4. **Run the read-only drift sensor:** `node {audit-tool} {manifest-path}` — it folds explicit + suspected
   supersession **plus** dead-references, missing/invalid frontmatter, placement, TL;DR, and freshness into
   one drift report. In **this** step apply only its tier-1/2 supersession annotations; **every other
   finding is reported here and reconciled by the separate, gated drift-fix skill — never auto-fixed inside
   the sync.**
5. **Output a "Freshness" section** in the roll-up summary: the sensor's high/med counts, what was marked
   superseded, what moved, which summaries/pointers were updated, and any `suspected_stale` left for the
   user.

## Step 8 — Outreach cadence *(OPTIONAL — {outreach-cadence})*

> **Guard: run this step ONLY when `{contact-register}.enabled`** (manifest
> `company_profile.contact_register`). Instances without a contact register skip it entirely — no empty
> section, no note. Cadence is `{cadence.outreach.shortlist_period}`, so a light-mode run inside that period
> may still run it.

Refresh the outreach loop off the just-updated register + roll-up. Each sub-step is a **gated / derived**
mechanism — the register is a live shared register (mutated only through gated rebuild or
CRUD-through-server), and every read recomputes status locally:

1. **Rebuild the register (gated).** Fold any per-instance contribution batches (e.g. mail-scan summaries)
   into the shared register via the gated rebuild — **dry-run is the default**; the real write is
   invariant-checked, timestamped-backup'd, and atomic (`{contacts-rebuild-tool}`). Never hand-edit the
   register in bulk.
2. **Run the contacts extractor:** `{contacts-tool}` → `contacts.json` (recomputes `{derived-status-enum}`
   status + derived company axes; nothing stored back in the register).
3. **Contact-select:** hand off to the **contact-select sub-skill** to emit this period's pooled, unassigned
   shortlist (`{contact-register}.shortlists_dir/<date>.md`, `_archive` rotation).
4. **Outreach-draft:** for accepted picks, hand off to the **outreach-draft sub-skill** (real-hook +
   claim-backing + sender `{voice-profile}`; archive-on-supersede).
5. **Re-extract:** `{extractor-tool}` again so the Contacts tab picks up the new shortlist + drafts.

Bookkeeping stays send-time (`Last contact` + `Notes` only, by the sender); status always recomputes at
extract — the sync never writes a status into the register.

---

## After all steps

Run the **ingest-cleanup sub-skill** inline on the window just processed, then everything else as **ONE
chained mechanical tail** (`{tail-script}`) — a single call, logged with timing, stopping on the first
error, with a dry-run switch. Never a hand-run list: a step that must be remembered is a step that drifts.
In order:

1. **Pre-publish re-scan** — `{rescan-tool}`: re-run the window scan against the Step-1 baseline and fail on
   any window item that arrived late or is cited by no summary (junk list excluded).
2. **Ledger appends** — processing/recording/provenance rows via the append-only write gate.
3. **State regen** — `{state-tool}` (write-state mode).
4. **Graph index** — `node {indexer-tool}`.
5. **Catalog walk** — `{walker-tool}` (write + prune).
6. **Cost row** — `{cost-tool}`: per-workflow/agent metered, cache and orchestrator usage appended to the
   run-cost ledger, idempotent on period + batch.
7. **Delta collection** — `{deltas-collector}`: ledger + digest, Overview activity lines, event candidates,
   to-do seeds, over the widened window when late items were processed.
8. **Extract** — `node {extractor-tool}` (parses the new roll-up, to-do, Overview TL;DRs and events into the
   dashboard JSON). If extract reports parse warnings, fix the **source** formatting — the roll-up format is
   the contract, not the extractor.
9. **Render** (finalize only) — `node {pdf-tool}`.
10. **Projection publish** — `{projection-tool} publish`: build-if-stale, redacted snapshot, self-check.
11. **Projection start** — `{projection-tool} start`: host-gated and idempotent; a no-op off the configured
    host or when a server already answers.
12. **Mirror commit** — commit the framework mirror repo when its tree is dirty (message keyed by period +
    batch, no push, a switch to hold it). A clean tree logs and passes.

`{state-file}` is auto-generated — never hand-edit it, and never write a "Current Status" narrative back
into `{hub-file}`. If the state tool misses something the user needs, add an attention-flag computation to
`{state-tool}` instead.
