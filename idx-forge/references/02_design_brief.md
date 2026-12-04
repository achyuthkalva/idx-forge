# 02_DESIGN_BRIEF

## 🎯 Verdict
The Design Brief is the single source of truth for a project. It is **both** an internal alignment tool **and** a client-facing sign-off instrument. Produce it before any other artefact. Use the BG-POSSTAL skeleton. Get one approver signed off in writing. Without this, every downstream artefact is built on assumption.

## 📖 Introduction
A design brief establishes a **formal, shared understanding of a project before any work begins**. It is the agreement that defines the background, goals, problems, outcomes, scope, stakeholders, timelines, artefacts, and learnings — so the team executes from one picture, not several.

On a real project the brief earns its place by doing six jobs:
- **Alignment** — points the design team, client, and business the same way *before* design starts, so effort isn't burned on the wrong target.
- **Definition** — turns vague asks into measurable, actionable problems and outcomes.
- **User focus** — names exactly who the users are and the contexts they work in.
- **Stakeholder clarity** — states who approves, who contributes, and who is only kept informed.
- **Conflict resolution** — becomes the reference everyone returns to the moment a dispute or doubt appears later.
- **Trust building** — shows the client the team truly understands the problem, which is what makes sign-off (and the relationship) hold.

**The cake-baking analogy.** Imagine baking your brother's birthday cake without asking anything first — you make extra shop trips, buy the wrong things, blow the budget, miss the party, or bake a cake he can't eat. Asking the *gathering questions* first — why, who for, likes and allergies, ingredients, quantity, budget, deadline — *is* the brief. The brief is simply those questions, asked before you start instead of discovered the hard way. Those same questions map straight onto the framework:

| Cake question | Brief component |
| :--- | :--- |
| Why make it? | Background / Goal |
| Who is it for? Any allergies? | Users / Problems |
| What does "good" look like, cheaply? | Outcomes |
| How big — how many people? | Scope |
| Who's involved? | Stakeholders |
| By when? | Timelines |
| What did we learn after? | Learnings |

## 📐 Scaffolding

| Field | Detail |
| :--- | :--- |
| 📥 Inputs | project request · stakeholder list · known constraints · prior research (if any) |
| 📤 Output | signed-off Design Brief covering the nine BG-POSSTAL components, or the signed brief-#1 with explicit deferrals in Startup mode (see `09_CONTEXT_ADAPTERS`) |
| ✅ Entry criteria | a project is requested. Mark the Approver as unresolved in the draft if the role is still open. |
| 🔁 Exit criteria | exactly one named Approver signs off on the brief. Confirm it in the meeting and record it in the minutes (MoM), per `08_STAKEHOLDER_OPERATIONS`. |
| ⏱️ Duration band | ~3 days for a 3-month project · ~1 month for a 2-year project · within a day for a startup brief-#1 (see `09_CONTEXT_ADAPTERS`) |
| 👍 Do | ground every problem in pain + cause + activity · pair every outcome with a measurable · name the primary user explicitly · close synchronously |
| 👎 Don't | start with solutions · list feature wishes as goals · skip the approver question · treat the brief as internal-only |

## 🧩 Concept — BG-POSSTAL
Nine components. Each has a definition, a formula where applicable, and a non-negotiable rule.

### B — Background
- *What it is:* the situation that prompted this project. Market context, organisational trigger, current state. It also orients the reader — what the product does, key terms, a high-level statement of the problem, and who the users are at a glance.
- *Example:* "A newly opened multispecialty clinic is losing patients because there is no visibility into doctor availability, wait times are long, queues are physical, and paper medical records get lost or tampered with." Notice it sets the scene and names the pain — but proposes no solution yet.
- *Rule:* one paragraph. No solutions. No goals.

### 👥 Users — the companion every brief needs
BG-POSSTAL has no "U", yet the whole brief is built around its users. Name them **before** the Goal:
- *Primary user(s):* the most significant actors. Designing well for them covers roughly **70% of the system's significance**.
- *Secondary user(s):* those who make the system run smoothly (e.g. lab technicians, pharmacists, nurses, admins, receptionists).
- *Rule:* name the primary user explicitly, and tie every Problem and Outcome back to a named user. A brief that cannot name its primary user is not ready.

### G — Goal
- *Formula:* `Goal = Why + How + Measurable`
- *Why:* the business reason this work exists
- *How:* the approach this project will take
- *Measurable:* a number or named threshold that defines success
- *Example:* "Improve the clinic's credibility **(Why)** by making the consultation process efficient **(How)**, giving patients a measurably faster recovery journey **(Measurable)**."
- *Rule:* if you cannot attach a number, the goal is not finished

### P — Problems (User + Business)
- *Where they come from:* primary research, audit analysis, stakeholder input, or business data — not invented at the desk.

| Type | Formula | Example |
| :--- | :--- | :--- |
| **User Problem** | `Pain + Cause + Activity` | "It takes extra effort **(Pain)** for patients to *manually* **(Cause)** inquire about services and find the right doctor **(Activity)**." |
| **Business Problem** | `Pain (to the business) + Cause + Activity` (name the affected metric) | "Waiting times rise and consultations per day drop **(Pain)** because doctors spend consultation time asking for health background **(Cause)** during the visit **(Activity)**." Affected metric: consultations/day. |

- *Rule:* list problems, do **not** rank them by feature impact. Rank them by end-to-end journey blockage (see *Logic* below).

### O — Outcomes (User + Business)
- *Formula:* `Outcome = Measurable + Approach`

| Type | What it captures | Example |
| :--- | :--- | :--- |
| **User Outcome** | what the user can now do, measurably, and how | "Effort to find a doctor drops by ~70% **(Measurable)** via a platform that shows real-time doctor info and availability **(Approach)**." |
| **Business Outcome** | what shifts for the business, measurably, and how | "Doctors save ~60% of consultation prep time **(Measurable)** because patient history and pre-collected info arrive with the booking **(Approach)**." |

- *Directional, not solution-locked:* the Approach states a high-level direction (e.g. "a digital platform with real-time doctor info"), it must **not** bias one specific UI. Use **"approximately"** when the exact number will fluctuate but the direction is certain (e.g. "effort reduced by ~70%").
- *Rule:* every Problem must have at least one Outcome paired to it. Quantifying outcomes is how a designer communicates the value of the work — it is what earns respect at the decision table.

### S — Scope
- *What it is:* a clear, measurable statement of exactly what you will solve and how much you will deliver. Build it from three parts:
  1. **Which users** you are designing for
  2. **Which experiences** you are solving (chosen from the major Problems, business needs, and time constraints)
  3. **Which deliverables and form factors** — e.g. responsive mobile, desktop screens, named breakpoints
- *Example (scope stated per user):* "**Patients** get responsive mobile + desktop for *online symptom assessment* and *managing appointments*. **Doctors** get desktop screens for *viewing appointment lists, accessing medical history, and prescribing*." Same project — but scope is pinned to each user and form factor, so no one imagines a native app or a billing module.
- *Also state:* what is in, what is out, and what is explicitly deferred to a later phase.
- *Rule:* the "out of scope" list is mandatory — silence is not scope. Naming the form factors stops the team imagining different deliverables.

### S — Stakeholders (the four roles)

| Role | Count | Owns / who |
| :--- | :--- | :--- |
| **Driver** | 1 | owns delivery — usually the UX or Lead UX Designer; one driver keeps direction coherent |
| **Approver** | exactly 1 | owns sign-off — multiple approvers cause conflicting directions and friction |
| **Contributors** | many | give feedback / execute — interaction & visual designers, prototypers, SMEs and data modellers |
| **Informed** | many | receive updates, no approval power — e.g. CEOs, VPs |

- *Rule:* exactly one Approver. If the client cannot agree on one, escalate (see `08_STAKEHOLDER_OPERATIONS`).

### T — Timelines

| Element | Detail |
| :--- | :--- |
| **What it is** | project start · brief sign-off date · phase milestones · target launch |
| **Gold-standard sequence** | Design Definition → Define Design Briefs → Internal Review → Client Review → Implement Client Feedback. A clear sequence like this is a real differentiator — everyone knows what to expect and when. |
| **Rule** | tie the timeline to the Approver's calendar, not the team's |

### A — Artifacts

| Element | Detail |
| :--- | :--- |
| **What it is** | the named deliverables this project will produce, each with a short description so nobody expects unpromised items |
| **Examples** | the brief itself, persona cards, experience maps, app scenarios, paper/digital workflows, sketches, low-fidelity wireframes, high-fidelity wireframes |
| **Rule** | list only artefacts you can defend producing within the timeline |

### L — Learnings
- *What it is:* what the team learned by producing the brief itself (assumptions surfaced, conflicts uncovered, decisions deferred). Capture it in three buckets:
  - **I like** — what went well (e.g. "the research-phase ideation was strong")
  - **I wish** — what could have been better (e.g. "I wish I'd had support for rough paper wireframes from my leads")
  - **What if** — an opportunity for next time (e.g. "what if we set a gold standard so the next project doesn't start from scratch?")
- *Rule:* this section grows with the project; it is not blank at brief sign-off.

## 🎯 MVP is defined at the brief
- The Minimum Viable Product is **named** in the brief — not in the workflows phase, not at engineering hand-off.
- MVP is prioritised by **end-to-end journey coverage**, not by feature scoring. The MVP is the smallest connected journey a user can complete from start to outcome.
- This is why Problems are ordered by journey blockage, not feature impact.

## 🧠 Logic — why the brief is shaped this way
- **Why nine components, in this order?** Each component answers a question that the next one assumes is settled:
  - **Background** → why does this exist?
  - **Goal** → what does success look like?
  - **Problems** → what's in the way?
  - **Outcomes** → what changes?
  - **Scope** → what's the boundary?
  - **Stakeholders** → who owns what?
  - **Timelines** → when?
  - **Artifacts** → what gets produced?
  - **Learnings** → what did we discover building this?
- **Why pair every Problem with an Outcome?** A Problem without an Outcome is a complaint. An Outcome without a Problem is a feature. Pairing them is the smallest unit of justified work.
- **Why prioritise Problems by journey, not by feature?** Because a partially-solved end-to-end journey delivers value; a fully-solved feature in a broken journey does not. The cake-baking analogy: a cake with frosting but no flour is not 80% of a cake.
- **Why exactly one Approver?** Diffused approval = no approval. If two people can say yes, two people can also say "wait, let me check with…" — which means neither is the approver.
- **Why is the brief both internal and client-facing?** Because the same alignment that prevents internal drift prevents client disputes. A second, sanitised "client version" creates a translation gap that surfaces at sign-off as conflict.

## 🎙️ Mentor Voice

> **Saurabh, Debrief 1**
>
> *"The brief is not a document you write once and forget. It is the only document that a project lives by. Every other artefact is a child of the brief."*

> **Saurabh, Debrief 1**
>
> *"MVP starts at the brief, not at the workflow. If you wait till workflows to define MVP, you have already scoped wrong."*

> **Saurabh, Debrief 1**
>
> *"You don't prioritise problems by which is biggest. You prioritise by which one, if solved, lets the user complete the journey end-to-end. A cake without flour is not 80 percent of a cake."*

> **Saurabh, Debrief 1**
>
> *"For a three-month project, you should be able to write the brief in three days. For a two-year project, you can take a month. The brief should be proportional to the project, not heroic."*

> **Prasad, Debrief 1**
>
> *"The brief is what the client signs. Don't keep two versions, one for the team and one for the client. That is where misalignment is born."*

## 🎬 Worked Example — Healthcare clinic
A single-location specialist clinic asks for a "patient portal redesign".

### B — Background
The clinic runs at 78% appointment-slot utilisation. Reception staff spend ~40% of their time on phone bookings and reschedules. The current patient portal has 12% monthly active usage among registered patients.

### G — Goal
- *Why:* reduce phone-booking load on reception so staff capacity shifts to in-clinic patient experience
- *How:* redesign the patient portal so self-service booking and rescheduling are the default path
- *Measurable:* lift portal-driven bookings from 18% to 60% of total bookings within 6 months of launch

### P — Problems

| Problem | Pain | Cause | Activity / Metric |
| :--- | :--- | :--- | :--- |
| **User Problem 1** — Patients abandon the portal because rescheduling requires re-entering all appointment context | repeating information | no state continuity across sessions | rescheduling a missed appointment |
| **User Problem 2** — First-time patients cannot book without calling because the portal hides specialist availability behind a generic "request appointment" form | invisible options | form-based intake | first-time booking |
| **Business Problem 1** — Reception throughput is capped by phone-call duration | staff cannot attend to in-clinic patients during peak phone hours | — | metric: in-clinic wait time |

### O — Outcomes

| Paired to | What changes | Measurable | Approach |
| :--- | :--- | :--- | :--- |
| **User Problem 1** | Returning patients reschedule in ≤ 2 taps, with appointment context auto-loaded | reschedule completion rate ≥ 85% | session continuity + one-tap reschedule |
| **User Problem 2** | First-time patients see specialist availability inside the booking flow itself | first-booking completion rate ≥ 70% | availability-first booking flow |
| **Business Problem 1** | Reception phone-time drops from 40% to ≤ 20% of staff hours | phone-booking volume reduction ≥ 50% | self-service deflection |

### S — Scope
- *In:* patient portal (web + mobile web); booking, rescheduling, specialist discovery; existing EMR integration points
- *Out:* native apps; payment redesign; insurance verification flows; reception staff dashboard
- *Deferred to v2:* multi-location support; patient history visualisation

### S — Stakeholders

| Role | Who |
| :--- | :--- |
| **Driver** | Head of Patient Experience |
| **Approver** | Clinic Director (single approver, confirmed in kick-off) |
| **Contributors** | Reception lead · IT lead · two senior specialists |
| **Informed** | Front-desk team · marketing |

### T — Timelines

| Milestone | Timing |
| :--- | :--- |
| Kick-off | week 0 |
| Brief sign-off | week 1 |
| Scenario map | week 2 |
| Workflows | week 4 |
| Wireframes | week 6 |
| Build start | week 8 |
| Launch target | week 16 |

### A — Artifacts

| Artefact |
| :--- |
| Signed Design Brief |
| Scenario Map |
| Workflows with effort estimates |
| Digital Wireframes |
| Hand-off pack for engineering |

### L — Learnings (captured during brief writing)
- The clinic has no canonical "patient journey" — three stakeholders described it three different ways. Resolved in the kick-off and captured in *Scope*.
- The reception team is a Contributor *and* an affected user — design must serve both perspectives.

## 🛡️ Defends against
See `10_DEFENCE_PITFALLS` for the full list. This phase specifically defends against:

| Pitfall | How this phase defends it |
| :--- | :--- |
| **Vague goals** (#1) | the `Goal = Why + How + Measurable` formula |
| **Scoping by screens** (#2) | Scope's mandatory in/out/deferred lists |
| **Generic rationales** (#3) | Problem ↔ Outcome pairing |
| **Stakeholder drift** (#4) | the one-Approver rule |
| **Brief treated as internal-only** (#9) | the dual-role framing |
| **MVP defined late** (#10) | naming MVP in the brief, prioritised by journey |

## 🔁 Hand-off cues

| Situation | Route to |
| :--- | :--- |
| Brief signed off and journey-priority Problems exist | `03_SCENARIO_MAP` |
| Approver question is unresolved | `08_STAKEHOLDER_OPERATIONS` |
| This is a startup project and the brief feels too heavy | `09_CONTEXT_ADAPTERS` (apply brief-#1 / brief-#2 cadence) |
| Need to defend a choice the brief makes | `10_DEFENCE_PITFALLS` |
