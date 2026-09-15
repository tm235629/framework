---
description: The manifest — the C→B contract. The reusable schema plus MetaOptics' filled instance (Instance Zero), and the single-source-of-truth risks the extraction surfaced.
references: None
status: current
context: framework-architecture
tags: [framework-meta]
---

# tooling/ — the manifest (C→B contract)

The **manifest** is the seam of the architecture (ARCHITECTURE §4): C infers it from a messy Drive;
every deterministic (B) tool is a pure function of it.

> **Reference instance:** MetaOptics (MOT) is the worked *reference instance* ("Instance Zero") throughout
> this folder. Its **filled** manifest and seed are **private** — they live at `../_instance/`
> (`manifest.mot.json`, `company-seed.json`), gitignored, not shipped. What ships here are the generic
> stand-ins: `manifest.example.json` and `company-seed.example.json`.

| File | What it is |
|------|------------|
| `config.schema.json` | The reusable manifest **schema** (JSON Schema 2020-12) — the *mechanism*. Splits into a `company_profile` (invariants shared across teammates) and a `person_profile` (focus-specific, partly filled by the focus-detector C module). |
| `manifest.example.json` | The **shipped synthetic** filled manifest — the default every `kb-*` tool reads, and the structure a new instance copies. The reference instance's real values are private (`../_instance/manifest.mot.json`). |
| `company-seed.example.json` | The **shipped synthetic** shared seed (`{ manifest_version, company_profile }`) a teammate copies verbatim. The reference instance's filled seed is private (`../_instance/company-seed.json`). |
| `kb-*.mjs` + [`TOOLS.md`](TOOLS.md) | The **B-library** — manifest-driven tools (`kb-index / extract / walk / audit / entities / focus / contacts / dashboard-config`), each a pure function of the manifest, validated against the reference instance (`_validation/`). Operator reference: `TOOLS.md`. |

## Who reads the manifest (design fact)
The **B-library in this folder is fully wired to it** — every `kb-*` tool is a pure function of the
manifest. What deliberately does **not** read it are the reference instance's own live tools
(`mot-tools.js`, `mot-walker`, its dashboard): per the co-development rule ([DECISIONS.md](../DECISIONS.md)
D5) we don't rewrite working tooling. Beyond parameterizing the B-library, the manifest (a) proves the
mechanism/instance split concretely, (b) is the template a teammate/new-company instance fills, and
(c) is the spec the focus-detector targets.

## Component classes the B-library does not cover yet (named, not built)

The reference instance's pipeline calls deterministic tools in classes the `kb-*` set has no counterpart
for. They are listed here so the accounting rule of [DECISIONS.md](../DECISIONS.md) S56 holds — a class an
instance runs that appears in neither column is drift, not an omission. Each is decided; none is ported.

| Class | What it does | Decided in |
|---|---|---|
| **ingest digest pre-pass** | HTML-strips and quote-unrolls a raw-mail window into one ordered digest per conversation, surfacing quoted-only messages the archive never stored as files; readers consume digests, never raw source. | S21, S34, S35 |
| **delta collector** | Reads the hand-authored `deltas:` records from summary frontmatter and fans each one out to every consumer (entity activity line, events row, report digest, to-do seed). | S20, S43 |
| **output gate / lint** | Runs every mechanically-checkable rule of the output schema against a draft and returns `pass` / `fail` / `unassessable` with a strict exit code. | S22, S33 |
| **rolling seed** | Rewrites the published period's cells into carry form as the next period's draft, so repetition is the exception an author must undo. | D-2026-09-05 |
| **pre-publish re-scan** | Re-runs the window scan against the step-1 baseline and fails on any window file no summary cites. | S43 |
| **cost ledger** | Derives the per-run cost row from the local harness transcripts — per-agent input / cache-write / cache-read / output **plus** the orchestrator main loop. | S23, S44 |
| **chained tail runner** | Executes the whole mechanical tail as ONE call with per-step timing, stopping on the first error, instead of one orchestrator turn per script. | S24 |
| **unattended maintenance runner** | Nightly catalog walk + drift audit + state regen under a run-lock, with a heartbeat written off the synced tree and no destructive flags. | S12 |
| **read-only projection publisher** | Builds a second, write-free entry of the dashboard, writes a redacted data snapshot, self-checks the redaction, and owns the server lifecycle behind a host gate. | D-2026-09-14, S55 |
| **intake router** | Routes every item in a drop-zone before anything reads it: `fast-path` / `duplicate` / `full-route`, owning the move so the model step stays report-only. | S48, S54 |
| **learnings recall** | Returns the prior learnings tagged for a pipeline stage, for injection into agent prompts as "verify still current". | S11 |

## How it's used
- **Validate** any instance against `config.schema.json`.
- **Teammate** (federated): copy `company_profile` verbatim (the shared seed); run the focus-detector to
  fill `person_profile.focus` from what dominates that person's Drive; add `extra_entities` for things the
  seed lacks (a CFO's banks/auditors). No central store.
- **New company**: re-derive `company_profile` from templates; only the *mechanism* transfers.

## Single-source-of-truth risks the extraction surfaced
Building the manifest exposed where MOT keeps one fact in several places (the manifest's job is to collapse these):

1. **Excludes list is triplicated** — `src/config/excludes.json` (read by `server.js` + `mot-tools.js`) **and**
   a hand-mirrored `SKIP_DIRS` in the C++ `mot-walker` (can't read JSON). Contents match today, ordering
   differs — exactly the drift the manifest should end (one source all tools read).
2. **`supply_chain_role` is uncontrolled** — 11+ free-form values in the wild with near-synonyms
   (`researcher`/`research`, `supplier`/`vendor`). Needs an enum before a B-tool can rely on it.
3. **`phase` enum has stray values** — canonical is `engaged/acquisition/dormant/internal/archived`, but
   `phase: target` and `phase: Design` exist in deep frontmatter. A good drift-audit signal to add.
4. **`skip_exts` lives only in the C++ walker** — not in `excludes.json`; lift it into the manifest when
   collapsing risk #1.

These are candidate follow-ups (see [../DECISIONS.md](../DECISIONS.md) parking lot), not blockers.
