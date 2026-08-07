# 09_CONTEXT_ADAPTERS

> **Provenance — read this.** This entire module is an **authored extension**. The study guide (Forge Evolution Draft) does **not** cover startup vs established cadence, and does not mention "brief-#1 / brief-#2". The specific thresholds below — *team size ≤ 8*, *budget < 4 weeks*, the *one-day / one-week* brief timings, the *"three or more"* rule — are **chosen rules of thumb**, not findings from the guide. Adjust them to your context; the principle (compress the cadence, never the principles) is what matters.

## 🎯 Verdict
The IdX chassis does not change between startups and established organisations — but the **cadence** does. Apply the right adapter or you will either over-engineer for a startup or under-document for an enterprise. Two adapters: **Startup mode** (compressed, brief-#1 / brief-#2 split) and **Established mode** (full BG-POSSTAL, formal sign-off).

## Section 1 — Established mode (default)
- **Brief duration:** ~3 days for a 3-month project · ~1 month for a 2-year project
- **All nine BG-POSSTAL components are produced before scenario mapping begins**
- **Sign-off:** synchronous + MoM, with named Approver from `08_STAKEHOLDER_OPERATIONS`
- **Scenario map:** 1–2 weeks, prioritised + consolidated, every Problem covered
- **Stakeholder cadence:** weekly working sessions with Driver + Contributors; Approver reviews at phase gates
- **Hand-off:** every phase produces its named artefact; nothing skipped

Established mode is the assumption unless the project explicitly fits Startup mode.

## Section 2 — Startup mode
Startups have less time, less stakeholder mass, and more pivots. The chassis still holds, but the cadence compresses.

### Brief-#1 (Day-1 brief)
- Produced within **one day** of project start
- Covers **Background, Goal, primary Problem, primary Outcome, primary Scope, Approver, and a 2-line MVP statement**
- The other BG-POSSTAL components (full Problem list, full Outcome pairing, Stakeholders beyond Approver, Timelines, Artifacts, Learnings) are explicitly **deferred to brief-#2**
- Approver still signed synchronously — even in a startup, the one-Approver rule holds

### Brief-#2 (expansion)
- Produced within **one week** of brief-#1
- Fills in the deferred BG-POSSTAL components against what was learned in week 1
- Re-confirmed by Approver — not re-signed (brief-#1 is the binding artefact)

### Scenario map in startup mode
- Compressed to **3–5 days**, not 1–2 weeks
- Coverage rule relaxed: every Main scenario must be mapped; Atypical / Edge / Error / External Influence can be deferred to v2 of the product if not journey-blocking
- Consolidation move (Step 5) is **non-negotiable** — startups need the innovation pocket more than enterprises do, not less

### Stakeholder cadence in startup mode
- Working sessions are short and frequent (daily 20-min syncs > weekly hour-long meetings)
- Driver and Approver may be the same de-facto person operationally, but the brief still names them as two roles — the dual role forces the dual perspective
- MoM is shorter but still produced — silence creates re-litigation later

## Section 3 — How to choose the adapter
Apply Startup mode when **three or more** of the following are true:
- Team size ≤ 8
- Project end-state is unknown beyond a 6-week horizon
- Approver and Driver report to each other directly (or are the same person operationally)
- No prior production design artefacts exist for this product
- Pivots are expected within the project's lifetime
- Budget for the design phase is < 4 weeks

Otherwise default to Established mode.

## Section 4 — What does NOT change between modes
The following are mode-invariant. They hold in startup mode too:
- One Approver rule (from `08_STAKEHOLDER_OPERATIONS`)
- Synchronous meeting close + MoM as receipt
- Goal = Why + How + Measurable
- Problem = Pain + Cause + Activity
- Outcome = Measurable + Approach
- MVP defined at the brief, prioritised by end-to-end journey coverage
- Scenario consolidation as the innovation move
- Pitfall defence mapping in `10_DEFENCE_PITFALLS`

Do not compress the principles. Compress the cadence.

## 🎙️ Mentor Voice

> **Saurabh, Debrief 1**
>
> *"In a startup, you don't have a month to write the brief. You write brief-#1 in a day. Then you write brief-#2 in a week. But you still write a brief — you don't skip it."*

> **Prasad, Debrief 1**
>
> *"The mistake teams make is they think startup mode means 'no process'. It doesn't. It means compressed process. The principles don't change, the calendar does."*

## 🛡️ Defends against

| Pitfall | How this phase defends it |
| :--- | :--- |
| **Over-engineered process for small teams** (#13) | brief-#1 / brief-#2 split |
| **Under-documented hand-offs in fast-moving teams** (#14) | mode-invariant MoM and Approver rules |
| **Pivots that erase prior alignment** (#15) | brief-#2 expansion ritual capturing what was learned |

## 🔁 Hand-off cues

| Situation | Route to |
| :--- | :--- |
| Mode chosen (Startup or Established) | proceed to `02_DESIGN_BRIEF` with the corresponding cadence |
| Mode unclear | default to Established mode and revisit at the brief review |
| Project is mid-flight and the wrong mode was applied | re-run brief-#2 ritual (or compress to brief-#2 if over-engineered) |
