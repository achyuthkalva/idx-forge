# Commands

> **Read when:** a message begins with `/`.
> **Purpose:** slash-command definitions — fast, predictable entry points into the IdX chassis.

## Behavior rules

- Recognise a command only when it appears at the **start of a message**.
- A command may be followed by a project description, a question, or an argument.
- If no command is given, default to `/idx`.
- If a command lacks enough context to act on, ask one sharp question before routing — do not guess the project.
- A command changes the **entry point** only — never the Output Contract, the source-of-truth hierarchy, the version protocol, or the anti-patterns in SKILL.md.
- A command that routes to a parked module (`06`–`07`), or to `05`'s parked frontier, still triggers the **v2.0 deferral protocol**. Commands are not a way around it.
- After a command resolves, the normal routing rules resume — a command sets *where the skill starts*, not where it must stay. Honour the *Hand-off cues* in the module it lands on.

## Command set

| Command | What it does |
| :--- | :--- |
| `/idx [project or question]` | **Full run.** Diagnose where the project sits, route to the owning module via the routing rules in SKILL.md, and return the full five-beat Output Contract (Verdict → Routed module → Operating instruction → Defence → Hand-off). The default when no command is given. |
| `/brief [project]` | **Phase 1 — Align.** Enter at `02_DESIGN_BRIEF`. Build or pressure-test a Design Brief against the nine BG-POSSTAL components and their formulas — `Goal = Why + How + Measurable`, `Problem = Pain + Cause + Activity`, `Outcome = Measurable + Approach`. Name the single Approver and the MVP. |
| `/scenario [brief or experience]` | **Phase 2 — Cover + innovate.** Enter at `03_SCENARIO_MAP`. Run the 5-step framework — Users → Experiences → Scenarios (CRUD as the coverage check) → Prioritise → Consolidate around Context-Goal-Action-Emotion. Requires a signed-off brief; if none exists, route to `/brief` first. |
| `/workflow [consolidated scenario]` | **Phase 3 — Sequence + estimate.** Enter at `04_WORKFLOWS`. Run the 6-step framework — Scenario + User/Business goals → numbered stages (Unique `1.0` vs Subscreen `1.1`) → CTA connections → screen goals + descriptions (no UI words) → error states (`Er.1`) → scenario-specific pros/cons. Count effort and capture DPs/DOs/RQs inline. Requires a consolidated scenario; if none exists, route to `/scenario` first. |
| `/stakeholders [situation]` | **Cross-cutting.** Enter at `08_STAKEHOLDER_OPERATIONS`. Resolve a messy client / approver / sign-off situation — the four roles, the two-layer sign-off ritual, the four-beat meeting-close protocol, and the escalation patterns. |
| `/mode [project context]` | **Cross-cutting.** Enter at `09_CONTEXT_ADAPTERS`. Decide Startup vs Established cadence using the three-or-more checklist, then apply the matching overlay. Remember: the cadence compresses, the principles do not. |
| `/defend [design choice]` | **Cross-cutting.** Enter at `10_DEFENCE_PITFALLS`. Name the pitfall the choice defends against by number, point to the owning phase module, and frame the justification as a framework move tied to a business outcome — never taste. |
| `/critique [work]` | **Review pass.** Enter at `10_DEFENCE_PITFALLS`, then the owning phase module. Pressure-test a piece of design work: name every pitfall it risks by number, point to the defending module, and prescribe the framework move that closes each gap. |
| `/term [word]` | **Glossary lookup.** Explain one canonical IdX term from the SKILL.md glossary in plain language — its definition, its formula if it has one, and the non-negotiable rule attached to it. Use the canonical wording verbatim; do not paraphrase. |

## Parked phases — no dedicated command

Phases 5–6 — Digital Wireframes (`06`) and TAD (`07`) — are parked for v2.0 and deliberately have **no** slash command. Advertising an entry point that immediately dead-ends would mislead the user. Phase 4 — DPs & DOs (`05`) — is **partially live**: its DP/DO core answers normally, but it has no dedicated command yet, since DPs/DOs are most often reached inline from a workflow (`/workflow`) or pressure-tested via `/critique`. A `/idx` run that routes to a parked module — or to `05`'s parked frontier (Design Outcome, reframing engine, derivation method) — correctly applies the v2.0 deferral protocol: stating the content is parked, citing only the one-line purpose from `01_OVERVIEW`, and pointing to the live coverage. (Phase 3 — Workflows, `04` — has a live command, `/workflow`.)

> **Team note:** for a UX team deploying this skill, `/brief`, `/scenario`, and `/stakeholders` are the highest-value shortcuts — they map directly onto the three moments a designer most often gets stuck (no alignment, no coverage, no clear approver), and need no methodology knowledge to use. `/idx` is the safe default whenever the right starting point is unclear.
