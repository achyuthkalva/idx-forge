<div align="center">
  <img src="./idx-forge/assets/icon.svg" alt="IdX Forge icon" width="88" height="88" />

# IdX Forge

**Turn an ambiguous product brief into a defensible interaction-design blueprint.**

`v1.5` · `Interaction Design` · `Codex`
</div>

---

IdX Forge is an interaction-design operating system for moving from a blank page to aligned, explainable decisions. It helps designers structure briefs, map complete scenario coverage, sequence workflows, estimate effort, manage stakeholder sign-off, and defend the reasoning behind each move.

It is built as a progressive-disclosure skill: the core file routes each request to one authoritative module, so the agent loads only the context needed for the task.

## What It Helps You Do

| When the project feels… | IdX Forge helps you… | Result |
| :--- | :--- | :--- |
| Too vague | Align the project with a BG-POSSTAL Design Brief | A signed-off source of truth |
| Too large | Map users, experiences, scenarios, and edge cases | Complete, prioritised coverage |
| Too tangled | Sequence workflows before deciding the UI | Clear stages, recovery paths, and effort |
| Too generic | Frame Design Problems and Design Opportunities within workflows | Stage-specific prompts for later design |
| Too political | Clarify roles, decisions, and sign-off | Faster stakeholder alignment |
| Too hard to defend | Trace choices back to risks and outcomes | Decision-grade rationale |

## The Operating Chassis

```mermaid
flowchart TD
    A["01 · Understand the system"] --> B["02 · Align the Design Brief"]
    B --> C["03 · Map and prioritise scenarios"]
    C --> D["04 · Sequence workflows and effort"]
    D -.-> E["05–07 · Standalone phases parked for v2.0"]
```

Cross-cutting modules strengthen the full chassis: stakeholder operations, context adapters, and a defence catalogue of common design pitfalls.

## Module Status

| Module | Purpose | Status |
| :--- | :--- | :--- |
| `00_INDEX` | Routing, glossary, and source-of-truth rules | ✅ Live in `SKILL.md` |
| `01_OVERVIEW` | System purpose and load-bearing principle | ✅ Live |
| `02_DESIGN_BRIEF` | BG-POSSTAL alignment and MVP framing | ✅ Live |
| `03_SCENARIO_MAP` | Coverage, prioritisation, and consolidation | ✅ Live |
| `04_WORKFLOWS` | Sequence, errors, screen goals, and effort | ✅ Live |
| `05_DPs_AND_DOs` | Standalone Design Problems and Design Opportunities | 🅿️ Parked for v2.0 |
| `06_DIGITAL_WIREFRAMES` | Testable low-visual artefacts | 🅿️ Parked for v2.0 |
| `07_TAD_LOOP` | Train · Analyze · Decide AI loop | 🅿️ Parked for v2.0 |
| `08_STAKEHOLDER_OPERATIONS` | Roles, meetings, escalation, and sign-off | ✅ Live |
| `09_CONTEXT_ADAPTERS` | Startup and established-project cadence | ✅ Live |
| `10_DEFENCE_PITFALLS` | Pitfall diagnosis and design defence | ✅ Live |
| `99_PROJECT_INSTRUCTIONS` | Operating contract and output discipline | ✅ Live in `SKILL.md` |

## Quick Start

1. Clone the `v1.5` branch using the command below.
2. Install the complete [`idx-forge/`](./idx-forge/) folder as a Codex skill. Use a separate project or skill location if you already use a different version under the same skill name.
3. Use `$idx-forge` in Codex. After invoking the skill, use ordinary language or start its arguments with a command from the table below.

```bash
git clone --branch v1.5 --single-branch https://github.com/achyuthkalva/idx-forge.git idx-forge-v1.5
cd idx-forge-v1.5
```

### Try It

```text
Use $idx-forge to draft a BG-POSSTAL brief for a clinic dashboard.

Use $idx-forge to find gaps in the Scenario Map for this signed-off brief.

Use $idx-forge to sequence a workflow for this confirmed consolidated scenario.

Use $idx-forge to help me justify this interaction choice to product and engineering.
```

## Command Palette

| Command | Best used for |
| :--- | :--- |
| `/idx` | Diagnose a project or question and route it to the right module |
| `/brief` | Create or refine the BG-POSSTAL Design Brief |
| `/scenario` | Map, prioritise, and consolidate scenarios |
| `/workflow` | Sequence a consolidated scenario and estimate effort |
| `/stakeholders` | Resolve approver, alignment, meeting, or sign-off friction |
| `/mode` | Choose startup or established-project cadence |
| `/defend` | Justify a design choice through the pitfall catalogue |
| `/critique` | Pressure-test existing work against the relevant phase |
| `/term` | Explain one canonical IdX Forge term |

## How The Skill Stays Reliable

- **One owner per concept:** each framework has a single source-of-truth module.
- **Progressive disclosure:** reference modules load only when a request routes to them.
- **Canonical vocabulary:** terms such as BG-POSSTAL, Scenario Map, Workflow, DP, DO, and RQ retain precise meanings.
- **Version honesty:** parked content is clearly deferred instead of being synthesized from generic design advice.
- **Business linkage:** design choices connect back to an outcome, risk, or decision.
- **Decision-grade output:** responses end with an operating move, defence, and hand-off—not only theory.

## Package Contents

| Path | Role |
| :--- | :--- |
| [`idx-forge/SKILL.md`](./idx-forge/SKILL.md) | Router, glossary, operating contract, status, and commands |
| [`idx-forge/agents/openai.yaml`](./idx-forge/agents/openai.yaml) | Skill interface and product metadata |
| [`idx-forge/assets/icon.svg`](./idx-forge/assets/icon.svg) | IdX Forge skill icon |
| [`idx-forge/references/`](./idx-forge/references/) | Ten framework modules plus command definitions |

## About this version
This branch contains a Codex adaptation of the Notion material for IdX Forge v1.5. It retains the three human checkpoints in the Notion operating instructions and uses the repository's published reference modules for supporting material. Workflows (`04`) are live, including inline DPs, DOs, and RQs. The standalone phases (`05`–`07`) are deferred. The [main branch](https://github.com/achyuthkalva/idx-forge/tree/main) carries v1.7.
