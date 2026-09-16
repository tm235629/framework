---
description: The one-page copy-pasteable LAUNCHER for the __Framework — stand up a focus-adapted instance of the knowledge-OS on a new Drive (MetaOptics is the reference instance the framework was extracted from). Path-picker + concrete stand-up steps + the exact agent prompt + the human gates to expect. Start here.
references:
  - path: bootstrap/teammate.md
    type: long-form
    note: The full same-company runbook this launcher front-ends — the default path; RUN.md is its TL;DR + copy-paste entry point.
  - path: tooling/company-seed.example.json
    type: source
    note: The shipped synthetic shared seed ({ manifest_version, company_profile }); a teammate copies their company's filled seed verbatim into manifest.json (Step 3 here).
  - path: tooling/TOOLS.md
    type: related
    note: Per-tool operator reference for the kb-* B-library the stand-up steps invoke (kb-index/kb-focus/kb-audit).
  - path: bootstrap/SETUP_SEQUENCE.md
    type: builds-on
    note: The full phased pipeline behind the path-picker; greenfield/brownfield/new-company branch from its top-level bifurcation.
status: current
context: framework-architecture
tags: [framework-meta]
node_kind: topic
---

# RUN — launch a Framework instance

**What this is:** the one-page launcher to stand up a focus-adapted instance of the knowledge-OS — an agent-navigable Drive — on a new machine. Copy the framework, install the tools, fill a manifest, run the kb-* chain, hand an agent the prompt below. (MetaOptics is **the reference instance ("Instance Zero")** the mechanism was extracted from; nothing below pastes a real reference-instance value.)

---

## 1. Pick your path

| Your situation | Path | Read |
|---|---|---|
| **Same company, new person** (a teammate gets their own focus-adapted instance) — the default, easiest path | **teammate** | [`teammate.md`](teammate.md) |
| **New company, empty Drive** (no content yet — design taxonomy from scratch) | greenfield | [`greenfield.md`](greenfield.md) |
| **New company, messy existing Drive** (content exists, needs inventory + restructure) | brownfield | [`brownfield.md`](brownfield.md) |
| **New company, deriving the company_profile from scratch** (only the *mechanism* transfers) | new-company | [`new-company.md`](new-company.md) |

> Most launches are **teammate**: the `company_profile` is already settled, so you *configure*, you don't *re-derive*. The other three rebuild the seed. Everything below walks the teammate path; the alternates differ only in Step 3 (you derive the `company_profile` instead of copying it).

---

## 1b. Host prerequisites

Check these on the target machine **before** Step 2 — each one fails late and confusingly otherwise.

- **Node (current LTS)** on the machine that runs the `kb-*` tools, and in particular on the machine that
  **serves the read-only projection** — the projection's bundle is built there, so a host without Node can
  publish a snapshot but never rebuild the view. Confirm the interpreter is on `PATH` for the shell the
  chained tail actually runs in, not only for an interactive login shell.
- **Python 3.12+**, and the pipeline scripts stay **stdlib-only** — no third-party frontmatter/YAML parser is
  assumed. Tools that prefer such a parser must degrade to the built-in fallback, and every validator
  **coerces the fallback's types** (the fallback yields strings where a real parser yields ints, dates and
  booleans) so a host without the optional package does not fail 100% of items (S54). Exercise each validator
  once with the fallback forced.
- **PowerShell 5.1 syntax constraints** where the chained mechanical tail is a PowerShell script: no `&&` /
  `||` chain operators (use `A; if ($?) { B }`), no ternary / null-coalescing / null-conditional operators,
  no un-indented-closing-delimiter mistakes in here-strings, and avoid redirecting a native executable's
  stderr inside the script. Write the tail for 5.1 unless a newer shell is a stated prerequisite.

---

## 2. Stand up an instance (teammate path)

Run on the **target** person's machine. `<DRIVE>` = their Drive root (e.g. `C:/Users/<them>/OneDrive - <Your Company>`). Forward slashes throughout.

> **cwd note:** the commands in this section run from **inside `tooling/`** (Step B `cd tooling`), so the tool scripts are unprefixed (`node kb-index.mjs …`). The rest of the docs (`docs/README.md`, `tooling/TOOLS.md`) write commands **repo-root-relative** (`node tooling/kb-index.mjs …`); both are the same command, just a different working directory.

**A. Get the framework onto the target machine.** Copy (or `git clone`) the whole framework repo to the target — either standalone, or as a `__Framework/framework/` folder inside their Drive. If it lives inside their Drive, it is already excluded from their graph (the manifest's `excludes.dirs` lists `__Framework`), so it never pollutes their index.

**B. Install the tools** (zero MOT coupling — tooling carries its own `package.json`):
```bash
cd tooling && npm install
```

**C. Create their `manifest.json`** — copy the shared seed's `company_profile` **verbatim**, then add a `person_profile`:
```bash
# 1. lift the shared invariants (company_profile) byte-for-byte from the seed:
node -e "const s=require('./company-seed.json'); const fs=require('fs'); \
  fs.writeFileSync('<DRIVE>/manifest.json', JSON.stringify({ \
    manifest_version: s.manifest_version, \
    company_profile: s.company_profile, \
    person_profile: { \
      person: { name: '<NAME>', email: '<EMAIL>', role: '<ROLE>' }, \
      root_override: '<DRIVE>', \
      focus: {} \
    } \
  }, null, 2) + '\n');"
```
`company_profile` is **identical for every teammate** — never edit it. `person_profile` is the only block they own (`person`, `root_override`, empty `focus` for now).

**D. Build the graph, then fill `focus`** (Step-2 of teammate.md — the one genuine reasoning step):
```bash
node kb-index.mjs "<DRIVE>/manifest.json" --out "<DRIVE>/data/graph-index.json"
node kb-focus.mjs "<DRIVE>/manifest.json" --graph "<DRIVE>/data/graph-index.json" --out "<DRIVE>/data/focus-proposal.json"
```
`kb-focus` writes a **focus PROPOSAL** (focus_verticals / focus_tiers / focus_contexts / focus_entities from work-depth + reference-centrality). **Review it at the human gate**, then paste the agreed subset into `person_profile.focus` and add any `extra_entities` the seed lacks (e.g. a CFO's banks/auditors — these stay local, never go back into the shared seed).

**E. Verify (dry-run sensor):**
```bash
node kb-audit.mjs "<DRIVE>/manifest.json" --json
```
Instance is up when `kb-index` builds without error and `kb-audit` shows **0 high-severity** findings (med/low are triaged on the standing drift loop). Optional: `kb-walk` (catalogs), `kb-extract` (dashboard cards), `kb-entities` (registry). The migration kit runs **only** on a messy brownfield Drive.

---

## 3. The agent prompt to paste

Hand the target agent exactly this (fill the three angle-bracket slots):

```
Read CLAUDE.md, then follow bootstrap/teammate.md to stand up my instance.
My Drive root is <PATH>. I am <NAME> (<ROLE>). Stop at each human gate.
```

---

## 4. Human gates to expect

The agent runs deterministically between these and **stops** at each:

1. **Approve the focus profile** — after `kb-focus`, confirm/edit the proposed `person_profile.focus` (verticals, tiers, contexts, entities) and the `extra_entities` list before it is written into `manifest.json`. This is the one reasoning call; the structural proposal is a *suggestion*, you decide.
2. **Approve any moves** — only on a brownfield Drive that needs restructuring. The migration kit (`inventory → plan-renames → apply-moves`) is **dry-run by default**; `--apply` requires explicit approval and is hard-refused on the protected MOT root. A clean per-person Drive skips this gate entirely.

When both gates pass and `kb-audit` is clean of high-severity findings, the teammate has a federated, focus-adapted instance on the shared mechanisms — no central login, no fresh design pass.
