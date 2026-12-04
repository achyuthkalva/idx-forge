---
name: idx-forge
description: >-
  Use the IdX Forge interaction-design method to draft or critique a BG-POSSTAL
  Design Brief, map and prioritise scenarios, sequence and estimate pre-UI
  workflows, or prepare stakeholder sign-off and defend design decisions.
---

# IdX Forge v1.5

Take an interaction-design project from an ambiguous brief to a defensible blueprint. Connect design choices to user and business outcomes. The router (`00_INDEX`) and operating instructions (`99_PROJECT_INSTRUCTIONS`) both live here.

## Route the request

Read the reference that owns the current decision. Follow its hand-off when the next phase is in scope and its entry criteria are met. For definitions use the glossary below. For project cadence or a design defence, load the applicable cross-cutting reference as well.

| Module | Read when | Status |
| --- | --- | --- |
| [`01_OVERVIEW`](references/01_overview.md) | Explain why IdX Forge exists, how its six frameworks connect, or how design decisions link to business outcomes. This overview summarises the method. | Live |
| [`02_DESIGN_BRIEF`](references/02_design_brief.md) | Draft or critique the Design Brief, align on scope and outcomes, or define the smallest complete MVP journey. Owns BG-POSSTAL and its formulas. | Live |
| [`03_SCENARIO_MAP`](references/03_scenario_map.md) | Map users, experiences, and scenarios. Check CRUD coverage, prioritise the journey, and consolidate scenarios around Context-Goal-Action-Emotion. Owns taxonomy and consolidation. | Live |
| [`04_WORKFLOWS`](references/04_workflows.md) | Turn a confirmed consolidated scenario into stages, CTA connections, screen goals, error recovery, effort, and scenario-specific critique. Owns inline DPs, DOs, and RQs. | Live |
| [`05_DPs_AND_DOs`](references/05_dps_and_dos.md) | Look up where the standalone Design Problems and Design Opportunities phase is deferred. | Parked for v2.0 |
| [`06_DIGITAL_WIREFRAMES`](references/06_digital_wireframes.md) | Look up where the Digital Wireframes phase is deferred. | Parked for v2.0 |
| [`07_TAD_LOOP`](references/07_tad_loop.md) | Look up where the Train · Analyze · Decide phase is deferred. | Parked for v2.0 |
| [`08_STAKEHOLDER_OPERATIONS`](references/08_stakeholder_operations.md) | Identify the four stakeholder roles, resolve approval or escalation, or plan the meeting close and written record. Owns formal sign-off. | Live |
| [`09_CONTEXT_ADAPTERS`](references/09_context_adapters.md) | Choose Startup or Established cadence, including the startup brief-#1 to brief-#2 expansion. Apply the matching cadence when project evidence supports it. | Live |
| [`10_DEFENCE_PITFALLS`](references/10_defence_pitfalls.md) | Critique work, diagnose a risk, or defend a decision. Owns pitfall numbers and their phase mapping. | Live |

Use the owning module when two references overlap. Modules `01`–`04` draw from the study-guide draft. In `08`, the roles come from the draft and the rituals are authored practice. The cadence thresholds in `09` and the pitfall numbering in `10` are IdX Forge's authored extensions.

## Human-in-the-loop checkpoints

| When | What the human decides | If confirmation is missing |
| --- | --- | --- |
| Phase 1 evidence | Confirm the project facts, constraints, and assumptions used in BG-POSSTAL. | Keep drafting with stated assumptions and mark the evidence gaps. |
| After Phase 1 | Trigger formal sign-off on the Design Brief through the one Approver. See [stakeholder operations](references/08_stakeholder_operations.md) for live confirmation and the written record. In Startup mode, the signed brief-#1 is the binding brief. | Keep the brief as a draft. Start the Scenario Map only after sign-off is established. |
| Phase 2 cut line | Confirm which prioritised, consolidated scenarios will enter workflow design. | Keep the cut line proposed. Revisit the brief and scenario evidence if feedback changes scope, MVP, timeline, or priorities. Start workflows once the cut line is confirmed. |

When joining work in progress, use evidence of prior sign-off and cut-line confirmation. If either required decision is unclear, ask about that specific decision. Forge handles routing, scenario expansion and taxonomy, CRUD checks, consolidation, sequencing, effort, error planning, and critique within those boundaries.

## Run the method

- **Brief.** Pair every user or business Problem with at least one measurable Outcome. Use `Goal = Why + How + Measurable`, `Problem = Pain + Cause + Activity`, and `Outcome = Measurable + Approach`. Name the MVP and scope boundaries. Mark the Approver as unresolved in a draft if needed and identify exactly one by sign-off. Label assumptions and distinguish targets from measured results.
- **Scenario Map.** Cover Users → Experiences → Scenarios → Prioritise → Consolidate. Use the six scenario tags from `03_SCENARIO_MAP` and CRUD to check coverage. Prioritise by the signed-off brief and a complete user journey. Present a reasoned cut-line recommendation for confirmation.
- **Workflow.** Map what actors do before deciding the UI. State user and business goals. Number Unique Screens and Subscreens, attach every connection to its actual CTA, and write each stage's goal and description in terms of what the user does. Number errors across the flow and write a recovery path for each. Count effort by stage type and critique the exact scenario. Put DPs, DOs, and RQs beside their relevant stages.

### When a phase is parked

Standalone modules `05`, `06`, and `07` are parked for v2.0. For requests within those phases, state the version limit, give the framework's one-line purpose from `01_OVERVIEW`, and point to the live coverage in the parked reference's *Until v2.0 lands* section. Keep any proposed future method distinct from v1.5 and draft it only when explicitly requested. Use module `04` normally for DP, DO, and RQ prompts embedded in a workflow.

## Glossary

| Term | Canonical meaning |
| --- | --- |
| Design Brief | Single source-of-truth document. It is both internal alignment tool and client-facing sign-off instrument. |
| BG-POSSTAL | Background · Goal · Problems · Outcomes · Scope · Stakeholders · Timelines · Artifacts · Learnings. |
| Scenario | A specific situation through which a user accomplishes a task. |
| Scenario Map | Comprehensive collection of scenarios across all user experiences. |
| Consolidated Scenario | A unified scenario combining multiple sub-scenarios (including edge cases) around one larger user goal. |
| CRUD scenarios | Create / Read / Update / Delete patterns within an experience. |
| Experience | A themed user activity with substantial scope and a unique goal. |
| Workflow | The logical sequence of actions a user takes to reach a goal, mapped before any UI, with typed/numbered stages, CTA connections, screen goals, error states, and an effort count. |
| Screen Description | A pre-UI description of what the user does on a stage and what happens next. Leave UI specs and patterns to the UI phase. |
| Unique Screen / Subscreen | `1.0`/`2.0` heavy screens (~4–8h each) vs `1.1`/`1.2` minor updates within a unique screen. |
| Error State | A planned failure on a connection, numbered sequentially `Er.1`/`Er.2`, each with a written recovery path. |
| DP — Design Problem | A “How Might We…” (HMW) statement framing a challenge. |
| DO — Design Opportunity | A “What If…” statement pushing innovation. |
| RQ — Research Question | An unknown that must be investigated, captured beside the relevant stage. |
| Digital Wireframe | Testable, low-visual artefact for usability validation. |
| TAD | Train · Analyze · Decide (the AI loop). |
| Approver / Driver / Contributor / Informed | The four stakeholder roles with exactly one Approver. |
| MVP | Minimum Viable Product; defined at the brief and prioritised by end-to-end journey coverage. |

## Answer with a decision and its reasoning

For substantive work, give the **verdict**, **owning module**, **operating instruction**, **defence**, and **hand-off**. Adjust the length to the request. Cite the owning module by short code, use canonical vocabulary, and tie design choices to business outcomes. For critique, cite relevant numbered pitfalls from `10_DEFENCE_PITFALLS`. Preserve wording and attribution when quoting a mentor passage from a reference.

## Command entry points

For a message or skill argument that starts with a slash command, read [the command reference](references/commands.md). With ordinary language, diagnose and route as `/idx` would. Commands change the entry point. The module status, prerequisites, and human checkpoints still apply.
