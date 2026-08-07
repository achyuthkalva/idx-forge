# 08_STAKEHOLDER_OPERATIONS

> **Provenance — read this.** Only the **four roles** (Driver · Approver · Contributors · Informed) are drawn from the study guide (Forge Evolution Draft, Part 1 §H). The operational rituals in this module — the two-layer sign-off, the four-beat meeting-close, the escalation patterns, the presentation principles — are an **authored extension**, built from practice and debrief notes, not the study guide. Treat the roles as canonical; treat the rituals as a strong, opinionated default you may adapt.

## 🎯 Verdict
Stakeholders are not an input to the design — they are part of it. Operationalise the four roles, lock down a single Approver, close every meeting synchronously, and use MoM (minutes of meeting) as the asynchronous receipt. Without these rituals, even a perfect brief drifts and even a perfect scenario map gets re-litigated.

## Section 1 — The four roles
- **Driver** (exactly 1): owns delivery cadence. The Driver runs the meeting, owns the brief artefact, and is on the hook for hand-off.
- **Approver** (exactly 1): owns sign-off. The Approver is the single person whose "yes" is binding. The Approver does not need to be senior — just empowered.
- **Contributors** (many): give feedback. Their input matters but does not bind.
- **Informed** (many): receive updates. They do not give feedback in the working session; they receive MoM.

**Non-negotiables:**
- One person cannot hold both Driver and Approver — the loop must close across two people.
- If the client refuses to name one Approver, do not start design work. Escalate.
- Contributors who behave like Approvers must be re-tagged or removed from the working session.

## Section 2 — Sign-off ritual
The brief is signed off in two layers:
1. **Synchronous confirmation** on the call: the Driver reads each BG-POSSTAL section aloud; the Approver says "yes" or names a specific change; the Driver captures the change live.
2. **Asynchronous receipt** in MoM: the MoM is sent within 24 hours, lists every decision and every changed line, and asks for written confirmation within a stated window.

Sign-off is not complete until both layers are present. Email-only sign-off is brittle; meeting-only sign-off is invisible.

## Section 3 — Meeting-close protocol
Every working meeting (kick-off, brief review, scenario walkthrough, hand-off) closes with the same four-beat ritual:
1. **Decisions made** — the Driver reads back every decision the meeting produced
2. **Owners and dates** — each open action item gets a named owner and a date
3. **What's not decided** — explicitly name what was discussed but deferred, and when it will be revisited
4. **Next checkpoint** — confirm the next meeting on the calendar before the call ends

If a meeting cannot close on these four beats, it has not finished — schedule a continuation rather than letting it dissolve.

## Section 4 — Presentation principles
When presenting design work to stakeholders:
- **Lead with the Goal from the brief** — every presentation reopens with the signed-off Goal, so the framing is the Approver's framing, not yours
- **Connect every design choice to a business outcome** (see `01_OVERVIEW` load-bearing principle) — "this works because X" is not enough; "this works because X, which produces business outcome Y" is the standard
- **Show the scenario, not the screen** — walk through a consolidated scenario from `03_SCENARIO_MAP`, not a screen tour. Stakeholders bond to scenarios; screens get nitpicked.
- **Defend with the framework, not with taste** — if challenged, point to the brief, the scenario taxonomy, or the workflow logic. Never "because it looks better".
- **Run the room** — you are the Driver. Take questions, but redirect off-topic discussion to MoM as parking-lot items.

## Section 5 — Escalation patterns
- **"We have two Approvers":** propose one as Approver and the other as senior Contributor; if rejected, escalate to whoever owns the project from the client's side.
- **"The Approver keeps deferring to a third party":** the third party is the real Approver; re-tag and rebuild the brief intake with them.
- **"A Contributor is blocking sign-off":** the Driver names the block in MoM and addresses it with the Approver, not with the Contributor.
- **"The Approver missed the meeting":** sign-off does not happen asynchronously. Reschedule the synchronous confirmation.

## 🎙️ Mentor Voice

> **Prasad, Debrief 1**
>
> *"If you don't know who the single approver is, you don't have a project, you have a discussion. Find the approver before you find the design."*

> **Saurabh, Debrief 1**
>
> *"Close the meeting synchronously. The MoM is the receipt, not the decision. The decision happens in the room."*

> **Prasad, Debrief 1**
>
> *"Stakeholders don't remember screens, they remember scenarios. Walk them through the user's day, not your file tree."*

## 🛡️ Defends against

| Pitfall | How this phase defends it |
| :--- | :--- |
| **Stakeholder drift** (#4) | the four-roles model and the one-Approver rule |
| **Meetings that don't close** (#11) | the four-beat meeting-close ritual |
| **Sign-off ambiguity** (#12) | the synchronous + asynchronous two-layer ritual |
| **Generic rationales** (#3) | the presentation principle of framework-based defence |

## 🔁 Hand-off cues

| Situation | Route to |
| :--- | :--- |
| Approver named and brief signed off | `02_DESIGN_BRIEF` (or `03_SCENARIO_MAP` if brief is complete) |
| Meeting closed and decisions captured | send MoM, then proceed to the next phase file |
| Escalation needed | the Driver flags to the project's senior owner; do not absorb the conflict silently |
| Startup mode and meeting cadence feels too heavy | `09_CONTEXT_ADAPTERS` |
