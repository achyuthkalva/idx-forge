# 10_DEFENCE_PITFALLS

> **Provenance — read this.** The **15-pitfall numbered catalogue** and the pitfall → phase mapping are an **authored synthesis**. Each pitfall traces to a real failure mode named or implied by the study guide (and by `01_OVERVIEW`'s symptom list), but the numbering, the catalogue structure, and the precise wording are IdX Forge's own. Cite a pitfall by number for shared shorthand — not as if the number came from the source.

## 🎯 Verdict
Every phase in the IdX chassis exists because a specific pitfall recurs in real-world design work. This file is the **map** — numbered pitfalls on one axis, defending phase files on the other. Use it as a quick lookup when defending a design choice in a review, when diagnosing why a project feels off, or when deciding which phase file to reread.

## The 15 pitfalls (catalogue)

| # | Pitfall | Defended by | Status |
| :--- | :--- | :--- | :--- |
| 1 | Vague goals ("make it intuitive") | `02_DESIGN_BRIEF` — `Goal = Why + How + Measurable` | ✅ Live |
| 2 | Scoping by screens / feature wishes | `02_DESIGN_BRIEF` — mandatory in/out/deferred Scope | ✅ Live |
| 3 | Generic rationales ("it looks clean") | `02_DESIGN_BRIEF` (Problem↔Outcome pairing) + `08_STAKEHOLDER_OPERATIONS` (defend with framework) | ✅ Live |
| 4 | Stakeholder drift / diffused approval | `02_DESIGN_BRIEF` (Stakeholders) + `08_STAKEHOLDER_OPERATIONS` (one-Approver rule) | ✅ Live |
| 5 | Happy-path-only coverage | `03_SCENARIO_MAP` — six-tag taxonomy + CRUD | ✅ Live |
| 6 | Generic patterns copied from reference apps | `03_SCENARIO_MAP` — users→experiences ordering + consolidation move | ✅ Live |
| 7 | Effort estimated by screen count, not complexity | `04_WORKFLOWS` — typed screen numbering (Unique vs Subscreen) + effort band + effort snapshot | ✅ Live |
| 8 | Edge cases dropped as "engineering problems" | `03_SCENARIO_MAP` — Error + External Influence as first-class tags | ✅ Live |
| 9 | Brief treated as internal-only document | `02_DESIGN_BRIEF` — brief is both internal AND client-facing | ✅ Live |
| 10 | MVP defined late (at engineering hand-off) | `02_DESIGN_BRIEF` — MVP named at brief, journey-prioritised | ✅ Live |
| 11 | Meetings that don't close | `08_STAKEHOLDER_OPERATIONS` — four-beat meeting-close ritual | ✅ Live |
| 12 | Sign-off ambiguity (email-only or meeting-only) | `08_STAKEHOLDER_OPERATIONS` — synchronous + MoM two-layer ritual | ✅ Live |
| 13 | Over-engineered process for small teams | `09_CONTEXT_ADAPTERS` — startup mode + brief-#1/brief-#2 split | ✅ Live |
| 14 | Under-documented hand-offs in fast-moving teams | `09_CONTEXT_ADAPTERS` — mode-invariant MoM + Approver rules | ✅ Live |
| 15 | Pivots that erase prior alignment | `09_CONTEXT_ADAPTERS` — brief-#2 expansion ritual | ✅ Live |

## Pitfalls partially defended (additional v2.0 coverage)
These pitfalls are catalogued here but their primary defence lands in a v2.0 module. Live modules provide partial upstream defence.

- **Vague low-fi wireframes ("boxes with lorem ipsum")** — primary defence in `06_DIGITAL_WIREFRAMES` (🅿️ v2.0). Current partial defence: clear brief and consolidated scenarios make the wireframe's job specific.
- **Designs that satisfy but don't delight** — primary defence in `05_DPs_AND_DOs` (🟡 Partially Live — the DP/DO core defends now; the Design Outcome dimension lands in v2.0). Reinforced by Emotion in Context-Goal-Action-Emotion (`03_SCENARIO_MAP`) and DPs/DOs/RQs captured inline in `04_WORKFLOWS`.
- **AI used as a shortcut instead of a catalyst** — primary defence in `07_TAD_LOOP` (🅿️ v2.0). Current partial defence: load-bearing principle in `01_OVERVIEW` (design → business outcome translation requires real data).
- **Static screens presented in place of interaction models** — primary defence in `06_DIGITAL_WIREFRAMES` (🅿️ v2.0). Current partial defence: `04_WORKFLOWS` maps function-first and connects stages via CTAs (the interaction model precedes the picture), plus scenario walkthrough in stakeholder presentations (`08_STAKEHOLDER_OPERATIONS`).

## How to use this file in a critique or review
1. Name the pitfall by number ("this is a #5 risk")
2. Point to the defending phase file
3. Read the section of that file that defends this pitfall
4. Apply the framework move, not the taste move

This is why every phase file has a *Defends against* block — it's a back-reference into this catalogue.

## 🎙️ Mentor Voice

> **Prasad, Debrief 1**
>
> *"Every framework in IdX exists because a designer somewhere lost the room. Each one defends a specific failure mode. Memorise the failure modes, not the frameworks."*

## 🔁 Hand-off cues

| Situation | Route to |
| :--- | :--- |
| Defending a design choice | cite the pitfall number + the defending phase file |
| A pitfall keeps recurring across projects | the defending file's ritual is being skipped; reread that file |
| Pitfall not in the catalogue | add it in v2.0 with a defending phase file; do not invent ad-hoc defences |
