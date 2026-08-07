<div align="center">
  <img src="./idx-forge/assets/icon.svg" alt="IdX Forge icon" width="88" height="88" />

# IdX Forge

**Turn an ambiguous product brief into a defensible interaction-design blueprint.**

`v1.7` · `Interaction Design` · `Decision-Grade Outputs` · `ChatGPT + Codex`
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
| Too generic | Frame Design Problems and Design Opportunities | Stronger, more deliberate concepts |
| Too political | Clarify roles, decisions, and sign-off | Faster stakeholder alignment |
| Too hard to defend | Trace choices back to risks and outcomes | Decision-grade rationale |

## The Operating Chassis

```mermaid
flowchart TD
    A["01 · Understand the system"] --> B["02 · Align the Design Brief"]
    B --> C["03 · Map and prioritise scenarios"]
    C --> D["04 · Sequence workflows and effort"]
    D --> E["05 · Frame Design Problems and Opportunities"]
    E --> F["06–07 · Test and amplify · parked for v2.0"]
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
| `05_DPs_AND_DOs` | Design Problem and Design Opportunity core | 🟡 Partially Live |
| `06_DIGITAL_WIREFRAMES` | Testable low-visual artefacts | 🅿️ Parked for v2.0 |
| `07_TAD_LOOP` | Train · Analyze · Decide AI loop | 🅿️ Parked for v2.0 |
| `08_STAKEHOLDER_OPERATIONS` | Roles, meetings, escalation, and sign-off | ✅ Live |
| `09_CONTEXT_ADAPTERS` | Startup and established-project cadence | ✅ Live |
| `10_DEFENCE_PITFALLS` | Pitfall diagnosis and design defence | ✅ Live |
| `99_PROJECT_INSTRUCTIONS` | Operating contract and output discipline | ✅ Live in `SKILL.md` |

## Quick Start

1. Download or clone this repository.
2. Install the complete [`idx-forge/`](./idx-forge/) directory as one skill.
3. Keep its internal paths unchanged—`SKILL.md`, `agents/`, `assets/`, and `references/` work together.
4. Invoke `@idx-forge`, or begin with one of the commands below.

```bash
git clone https://github.com/achyuthkalva/idx-forge.git
cd idx-forge
```

### Try It

```text
@idx-forge /brief Help me align a multi-speciality clinic dashboard project.

@idx-forge /scenario Pressure-test whether this signed-off brief covers the important edge cases.

@idx-forge /workflow Turn this consolidated scenario into a numbered, estimable workflow.

@idx-forge /defend Help me justify this interaction choice to product and engineering.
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

## Release Integrity

This repository publishes the complete installed **IdX Forge v1.7** package. The release is checked for:

- valid skill frontmatter and folder structure;
- complete module and command coverage;
- valid agent metadata and SVG asset presence;
- accidental credentials or private-key material;
- file-level integrity between the installed source and the published repository.

---

<div align="center">
  <strong>Align the brief. Cover the scenarios. Sequence the work. Defend the decision.</strong>
</div>
