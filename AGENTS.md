---
description: Agent guide for the __Framework project — a reusable system to replicate the MetaOptics knowledge-OS for teammates then other companies. Concise hub; routes to the detailed docs.
references: None
status: current
context: framework-architecture
tags: [framework-meta]
---

# __Framework — agent guide

> **MetaOptics / MOT = the reference instance ("Instance Zero").** A cited worked example, not the
> subject — the mechanism here is company-agnostic.

A reusable system for standing up a knowledge-OS-style, agent-navigable Drive on a **new** Drive —
first a **teammate** (their own focus-adapted instance), later a **different company**. This folder is
the reusable **mechanism**; the reference instance's own `__Operations/Documentation/Standards/`,
`__Projects/`, etc. are the worked **instance**. Keep the two apart — never copy the reference instance's
filled-in content in here.

## Core model (one breath)
- **B + C, with C as the core and A a gate.** Determinism-first: route every decision to the lowest viable
  rung — **B** deterministic manifest-driven tools · **C** managed agent reasoning · **A** human gate (fires
  only when a decision is both low-confidence *and* hard-to-reverse).
- **The manifest** (`tooling/config.schema.json` → a filled `manifest.json`) is the **C→B contract**: C infers
  it from a messy Drive; B tools are pure functions of it.
- **Federated, not centralized:** each teammate runs their own instance, seeded from shared company-invariants
  and adapted to their focus. Confidential data stays local.
- **Closed control loop:** setpoint = manifest + Standards · sensors = drift auditors · actuators = org/sync skills.

## Read this for…
| You're doing… | Read |
|---|---|
| Orientation / the B/C/A model | [README.md](README.md) |
| The architecture (6 layers, the B→C→A ladder, the manifest, drift loop, federation) | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **Status / live state + decisions — read FIRST when resuming** | [DECISIONS.md](DECISIONS.md) — "Current state" block at the top |
| The idealized setup pipeline + bifurcations | [bootstrap/SETUP_SEQUENCE.md](bootstrap/SETUP_SEQUENCE.md) |
| **Stand up a NEW instance — the ENTRY POINT, pick the path** | [bootstrap/teammate.md](bootstrap/teammate.md) (same-company) · [greenfield](bootstrap/greenfield.md) · [brownfield](bootstrap/brownfield.md) · [new-company](bootstrap/new-company.md) |
| Run / reference the B-library tools | [tooling/TOOLS.md](tooling/TOOLS.md) |
| The manifest (C→B contract) + a worked example | [tooling/config.schema.json](tooling/config.schema.json) · [tooling/manifest.example.json](tooling/manifest.example.json) |
| A concrete build increment | [slices/](slices/) — `drift-detection/` = sensor + actuator, built on the reference instance |
| Framework-level lessons (graduate into templates) | [Learnings/](Learnings/) |

> **Instance Zero note:** the filled private files live at `../_instance/{manifest.mot.json, company-seed.json, instance-zero/}` — not in this repo.

## Working here
- **Mechanism vs instance:** put reusable templates/tools here; extract abstractions *from* working
  reference-instance artifacts, don't speculate ahead of one.
- **Co-development with the reference instance is a learning link, not a mandate** — additive only; do
  **not** rewrite its working tooling (the walker, the sync skill, the dashboard).
- **Exemplify the graph rules these docs preach:** every `.md` carries `description` + typed `references` (valid
  vocab only — never `parent`/`child`, containment is free; define each edge once).
- File changes follow the reference instance's three autonomy tiers; record decisions in `DECISIONS.md`, lessons in `Learnings/`.
- **Mirror rule (D6):** any change to an instance's process surface (skills, pipeline steps, scripts, standards, cadences) is reflected here in generalized form in the same session — a `DECISIONS.md` session block at minimum, template/slice updates where a proven artifact exists. The instance's pipeline commits the mirror as the last link of its mechanical tail (no push) — write the entries before that call.
