# Commands

> **Read when** a message or the arguments supplied to the skill begin with `/`.
> **Purpose:** slash-command definitions — fast, predictable entry points into the IdX chassis.

## Behavior rules

- Recognise a command at the start of a message or at the start of the arguments supplied to the skill.
- A command may be followed by a project description, a question, or an argument.
- If no command is given, default to `/idx`.
- If a command lacks enough context to act on, ask one sharp question before routing — do not guess the project.
- A command changes the **entry point** only — never the Output Contract, the source-of-truth hierarchy, the version protocol, or the anti-patterns in SKILL.md.
- A command that routes to a parked module (`05`–`07`) follows the **v2.0 deferral protocol**. Inline DP, DO, and RQ prompts in `04_WORKFLOWS` remain available.
- After a command resolves, the normal routing rules resume — a command sets *where the skill starts*, not where it must stay. Honour the *Hand-off cues* in the module it lands on.

## Command set

| Command | What it does |
| :--- | :--- |
| `/idx [project or question]` | **Full run.** Diagnose where the project sits, route to the owning module via the routing rules in SKILL.md, and return the full five-beat Output Contract (Verdict → Routed module → Operating instruction → Defence → Hand-off). The default when no command is given. |
| `/brief [project]` | **Phase 1 — Align.** Enter at `02_DESIGN_BRIEF`. Build or pressure-test a Design Brief against the nine BG-POSSTAL components and their formulas — `Goal = Why + How + Measurable`, `Problem = Pain + Cause + Activity`, `Outcome = Measurable + Approach`. Name the MVP and resolve the single Approver by sign-off. |
| `/scenario [brief or experience]` | **Phase 2 — Cover + innovate.** Enter at `03_SCENARIO_MAP`. Run the 5-step framework — Users → Experiences → Scenarios (CRUD as the coverage check) → Prioritise → Consolidate around Context-Goal-Action-Emotion. Requires a signed-off brief; if none exists, route to `/brief` first. |
| `/workflow [consolidated scenario]` | **Phase 3 — Sequence + estimate.** Enter at `04_WORKFLOWS`. Run the 6-step framework — Scenario + User/Business goals → numbered stages (Unique `1.0` vs Subscreen `1.1`) → CTA connections → screen goals + descriptions (no UI words) → error states (`Er.1`) → scenario-specific pros/cons. Count effort and capture DPs/DOs/RQs inline. Requires a signed-off brief and confirmation that the prioritised, consolidated scenario is in the workflow cut line. If sign-off is missing, route to `/brief`. If the scenario or cut-line confirmation is missing, return to `/scenario`. |
| `/stakeholders [situation]` | **Cross-cutting.** Enter at `08_STAKEHOLDER_OPERATIONS`. Resolve a messy client / approver / sign-off situation — the four roles, the two-layer sign-off ritual, the four-beat meeting-close protocol, and the escalation patterns. |
| `/mode [project context]` | **Cross-cutting.** Enter at `09_CONTEXT_ADAPTERS`. Decide Startup vs Established cadence using the three-or-more checklist, then apply the matching overlay. Remember: the cadence compresses, the principles do not. |
| `/defend [design choice]` | **Cross-cutting.** Enter at `10_DEFENCE_PITFALLS`. Name the pitfall the choice defends against by number, point to the owning phase module, and frame the justification as a framework move tied to a business outcome — never taste. |
| `/critique [work]` | **Review pass.** Enter at `10_DEFENCE_PITFALLS`, then the owning phase module. Pressure-test a piece of design work: name every pitfall it risks by number, point to the defending module, and prescribe the framework move that closes each gap. |
| `/term [word]` | **Glossary lookup.** Explain one canonical IdX term from the SKILL.md glossary in plain language — its definition, its formula if it has one, and the non-negotiable rule attached to it. Use the canonical wording verbatim; do not paraphrase. |

## Parked phases — no dedicated command
Standalone DPs & DOs (`05`), Digital Wireframes (`06`), and TAD (`07`) are parked for v2.0. Route those requests through `/idx` to the deferral protocol in `SKILL.md`. Use `/workflow` for inline DPs, DOs, and RQs.
