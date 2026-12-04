# 03_SCENARIO_MAP

## 🎯 Verdict
The Scenario Map is how you guarantee end-to-end coverage *and* find the innovation pockets that generic patterns miss. Map every experience, then within each experience map every CRUD scenario, then prioritise, then consolidate edge cases under bigger goals. Without this, your design hold only on the happy path — and your differentiation is whatever the first reference app already did.

## 📖 Introduction
Before any design begins, you map *every* possible thing a user might do — so the project is comprehensive and correctly scoped within its constraints. Two words sound alike here and must not be confused:

- **Scenario Map** — the *whole collection* of use cases a user could meet across a product (signing up, logging in, recovering a forgotten password, and so on). It is the map.
- **Scenario** — a *single* situation or touchpoint: how a user performs a specific task toward the goal of a larger experience (e.g. recovering a password, or changing a username). It is one place on the map.

In practice the map is your coverage insurance: it is how you can stand in front of stakeholders and show that nothing important was missed *before* a single screen is drawn.

## 📐 Scaffolding

| Field | Detail |
| :--- | :--- |
| 📥 Inputs | signed-off Design Brief · primary user(s) named in brief · journey-prioritised Problem list |
| 📤 Output | prioritised + consolidated scenario list with explicit taxonomy tags and Context-Goal-Action-Emotion structure |
| ✅ Entry criteria | brief is signed off; primary user and journey are unambiguous |
| 🔁 Exit criteria | every Problem in the brief has at least one consolidated scenario covering it; every consolidated scenario carries Context, Goal, Action, Emotion |
| ⏱️ Duration band | ~1–2 weeks for a 3-month project · scale linearly |
| 👍 Do | list users before experiences · use CRUD as a coverage check · tag every scenario by type · consolidate around user goals, not screen flows |
| 👎 Don't | start at "screens" · jump to wireframes from the scenario list · drop edge cases instead of consolidating them · confuse experiences with features |

## 🧩 Concept — the 5-step framework

### Step 1 — Users
List every distinct user type the product must serve. Cite them by role and primary motivation, not by demographic alone. This is usually already established in the brief.
- *Primary user(s):* named in the brief
- *Secondary user(s):* affected but not the design centre
- *Adjacent user(s):* internal staff, partners, regulators — anyone who touches the system
- *Example (restaurant management app):* the users include the manager, chef, receptionist, waiter, and accountant — with the **customer** as the primary user. List them all before mapping a single experience.

### Step 2 — Experiences
For each user, list the themed activities that user undertakes. An **Experience** is a themed user activity with substantial scope and a unique goal — it is **bigger than a task and smaller than the product**, and it is **not** a feature and **not** a screen.
- *Apply the size test, not a head-count.* A rich product can have ten or more legitimate experiences — a clinic patient alone may have awareness, onboarding, validation, searching, scheduling, pre-consultation, post-visit, support, advocacy, managing. Don't cap the number; apply the test. If an item is smaller than "a theme with its own goal", it's a task, not an experience.
- *Journey vs Experiences.* A user **journey** is sequential and chronological (sign up → … → book). **Experiences** are **non-sequential** — a user can jump into one at any time (troubleshooting, support, changing a password). Map the experiences, not only the journey.
- Name each experience as a noun phrase from the user's perspective ("Reschedule an appointment", not "Calendar UI").

**The ladder (this is the part people skip).** An experience sits inside a clear hierarchy — getting this ladder right is what stops you mislabelling a task as an experience:

| Level | Plain meaning | Restaurant-app example |
| :--- | :--- | :--- |
| 🏢 **Product / Ecosystem** | the whole system the user interacts with | the restaurant app |
| 🎯 **Experience (the Theme)** | a big user need with one goal; *non-sequential* | "booking a table" |
| 🧱 **Scenario (the Task)** | a specific situation / way to do it | "book a table for tonight" · "book several tables for a birthday" · "book a table needing extra privacy" |

**The same idea across industries** (so the intuition transfers):
- **Healthcare (patient):** awareness, learning, onboarding, promotions, validation, searching, scheduling, pre-consultation, post-visit, troubleshooting, support, advocacy, managing.
- **E-commerce:** "buying a product", "returning a product" — plus finding, shortlisting, comparing.
- **Clinic appointment:** self-diagnosis, finding a doctor, evaluating the doctor, booking — three of which are later *combined* into one consolidated goal ("get better, easily and quickly").

### Step 3 — Scenarios (CRUD as coverage check)
For each experience, generate scenarios using **CRUD** as a completeness lens:
- **C — Create:** the user adds something new to the system
- **R — Read:** the user views, searches, filters, or compares
- **U — Update:** the user modifies something already in the system
- **D — Delete:** the user removes something from the system

**How rich must a scenario be?** Far richer than the happy path. For each experience, capture three layers:
- **Tasks (best cases):** the expected flows a user will predictably take to finish the goal.
- **Features & flexibilities:** the realistic nuances and filters users will *want* — e.g. find a specialist within a 10-mile radius, filter doctors by insurance accepted and reviews, request a virtual consult with a non-local expert, or compare who has the soonest free slot.
- **Edge cases:** rare situations you must still predict, because users rarely behave exactly as expected — e.g. the clinic cancels and the patient must rebook, the chosen doctor becomes unavailable and the patient must check a replacement's credentials, or the patient is at the hospital with no cash and needs an online-payment option. Skip these and the whole experience can fall apart.

*Worked example — a dental appointment through CRUD:*
- **Create:** the patient schedules a dental appointment for tomorrow.
- **Read:** having forgotten the details, the patient checks the appointment time and clinic location.
- **Update:** a clash comes up, so the patient reschedules.
- **Delete:** plans change, so the patient cancels.

Each scenario gets a **type tag** from this taxonomy:
- **Main** — the canonical happy-path scenario
- **Atypical** — a variant that is common but not canonical (different starting point, different device, different motivation)
- **Edge** — a rare scenario the product must still handle correctly
- **Special** — a rare but *expected* event with its own rules (e.g. a one-time promotional code, a seasonal or special medical event)
- **Error** — the user (or system) does something that breaks the expected flow
- **External Influence** — something outside the product changes the scenario (network loss, third-party delay, regulation, time-of-day)

### Step 4 — Prioritise
Prioritisation is the bridge between brainstorming *every* possibility and designing only what matters first. A project can throw up 100+ scenarios; this step ranks them down to a tight list — **objectively and defensibly**, against the brief. Earlier you deliberately *diverged* — e.g. listing one onboarding scenario via coach-marks and a separate one via a chatbot — to be sure nothing was missed. Now you *converge*.

**The MVP is set at the brief, not here.** This step does **not** decide *what* the product is — that boundary (the MVP) is already drawn in `02_DESIGN_BRIEF`, prioritised by end-to-end journey coverage. Prioritisation *ranks against* that journey; it does not reopen scope.

**Rank by three rules, in sequence:**
1. **Journey-priority coverage (first):** scenarios covering the brief's highest-priority Problems rank first. The scenario that unblocks the most important leg of the journey wins the top slot.
2. **Type weighting (second):** every **Main** scenario must ship; **Atypical**, **Edge**, and **Special** ship only if they affect a journey-priority Problem; **Error** and **External Influence** ship only if their failure would break user trust.
3. **Frequency weighting (third, the tiebreaker):** among comparable scenarios, the one that occurs more often wins — daily beats yearly.

The output is an **ordered scenario list, not a screen list** — and one whose order can be explained back to the brief at every step.

**It's a recommendation, not a vote.** A designer's job is *not* to ask stakeholders what to prioritise and write down their preferences — those are shaped by personal taste and business pressure. It is to apply professional judgment and **present a reasoned recommendation**. Defending a cut line with evidence from the brief, rather than a show of hands, is core to a designer's credibility.

**Pushback is a signal, not a reshuffle.** A correct prioritisation should read as a faithful reflection of the current brief, scope, and MVP. So if stakeholders push for substantial changes, that is **not** a simple reordering — it signals that an underlying assumption in the brief may have shifted. Revisit the **brief, scope, objectives, constraints, MVP, and timelines**, rather than silently reshuffling the list.

**On the worksheet (in practice):**
- **Highlight the core** — after expanding every possibility, mark the most critical scenarios for round one; annotate each with its type tag and rough frequency so the three rules are visible.
- **Weigh whole experiences, not just micro-scenarios** — e.g. *account management*, *scheduling*, and *managing appointments* often outrank others for a foundational MVP.
- **Park the secondary needs** — experiences like *onboarding*, *communication*, and *adoption* are real but explicitly parked until after the primary MVP is designed.

**The bridge to consolidation.** Prioritisation is exactly what *makes* consolidation possible: once you hold a tight, highlighted list, you can compare and contrast those survivors and see which ones combine. The goal of this whole step is to shrink a sprawling web down to a very tight list, so that in the next step you only spend effort ideating the most important user goals.

### Step 5 — Consolidate (Context-Goal-Action-Emotion)
Consolidate sub-scenarios (especially Edge cases) under a larger user goal so that one designed flow handles many situations. Instead of designing "finding", "evaluating", and "booking" separately, you combine them into one master scenario. Each consolidated scenario carries the **Context-Goal-Action-Emotion** structure:
- **Context:** who the user is, and the situation causing the need (where, when, on what, why-now)
- **Goal:** what they want to achieve, and the key success metrics
- **Action:** the specific steps they take to get there
- **Emotion:** what the user *feels* at the end — the empathy addition that pushes a design from *satisfying* toward *delightful*

*Example 1 — standard:* "Jenny, a 25-year-old engineer in Bangalore, has a worsening fever **(Context)**. She urgently needs a credible, nearby doctor, fast **(Goal)**. She Googles, finds Clinico, filters by her symptoms, and books **(Action)**. She feels reassured and confident she's on the right path to recovery **(Emotion)**." One scenario quietly absorbs discovery, finding, comparing, and booking.

*Example 2 — edge case folded in:* "A 45-year-old diabetic retiree in Hyderabad notices blood-sugar swings **(Context)** and wants to book a follow-up on the website **(Goal)** — but he's forgotten his password. He recovers it, checks his records, and books **(Action)**. He feels in control and relieved **(Emotion)**." The forgotten-password edge case lives *inside* the main flow, not as a separate design.

**The key strategy:** by folding edge cases (like a forgotten password) directly into consolidated scenarios, you produce a tight, efficient list of flows to ideate — instead of dozens of disjointed solutions. Consolidation is the innovation move: one flow covering five edge cases tends to outperform five separate flows.

## 🧠 Logic — why the map is shaped this way
- **Why users → experiences → scenarios, not the other way?** Starting at scenarios biases you toward your reference app's flows. Starting at users forces you to enumerate intent before form.
- **Why CRUD?** Because designers reliably miss Update and Delete. CRUD is a memory aid, not a taxonomy of intent.
- **Why a six-tag taxonomy?** Because "happy path vs edge case" is too coarse. Atypical scenarios get dropped as edge cases; Special events get forgotten; Error and External Influence get dropped as engineering problems. The six-tag taxonomy keeps them all in the designer's view.
- **Why consolidate?** Because shipping eight edge-case flows fragments the experience and balloons effort. One flow handling eight situations is the design lever — and it is where innovation lives.
- **Why Context-Goal-Action-Emotion?** Action alone produces feature lists. Adding Context tells you when the flow triggers. Adding Goal tells you why it matters. Adding Emotion tells you what the design has to do beyond function — the difference between satisfied and delighted.

## 🎙️ Mentor Voice

> **Prasad, Debrief 1**
>
> *"Most designers go from brief straight to screens. That's why the work feels generic. The scenario map is the layer that's missing — it's where you decide what the product actually has to handle."*

> **Prasad, Debrief 1**
>
> *"CRUD isn't a framework, it's a memory aid. Every time I ask designers about Update and Delete, they realise they had only designed for Create and Read. That's where products break."*

> **Saurabh, Debrief 1**
>
> *"Don't drop edge cases. Consolidate them. If five edge cases share a user goal, you have one consolidated scenario, not five exceptions. That consolidated scenario is usually where the innovation is hiding."*

> **Saurabh, Debrief 1**
>
> *"Context, Goal, Action, Emotion. If you only have Action, you have a feature. If you have Goal and Action, you have a flow. If you have all four, you have a designed experience."*

## 🎬 Worked Example — Uber-style ride hailing
Illustrative only — not the IdX healthcare worked example, used here because ride-hailing makes CRUD and consolidation visible.

### Step 1 — Users
- *Primary:* Rider
- *Secondary:* Driver-partner
- *Adjacent:* Support agent · city operations · payment-provider

### Step 2 — Experiences (Rider)
- Hail a ride
- Manage a ride in progress
- Review and pay after the ride
- Manage saved places and preferences
- Handle issues (lost item, dispute, refund)

### Step 3 — Scenarios (for "Hail a ride")

| Scenario | CRUD | Type |
| :--- | :--- | :--- |
| Book a ride from current location to a known address | C | Main |
| Book a ride from a saved place (Home / Work) | C | Main |
| Book a ride for someone else (different drop-off contact) | C | Atypical |
| Book a scheduled ride for 3 hours from now | C | Atypical |
| Search for nearby drivers without booking | R | Main |
| View fare estimate before booking | R | Main |
| Change drop-off location after booking but before driver assigned | U | Atypical |
| Change drop-off location after driver is on the way | U | Edge |
| Cancel the ride within the free-cancel window | D | Main |
| Cancel after the free-cancel window (with fee) | D | Atypical |
| Booking fails because no drivers available | C | Error |
| Booking fails because payment method declined | C | Error |
| Surge pricing triggered mid-booking | C | External Influence |
| App loses network mid-booking | C | External Influence |

### Step 4 — Prioritise (excerpt)
1. Book from current location → known address (Main, daily, journey-priority Problem #1)
2. Book from saved place (Main, daily)
3. View fare estimate (Main, daily)
4. Cancel within free window (Main, weekly)
5. Change drop-off after driver assigned (Edge, weekly — affects trust)
6. App loses network mid-booking (External Influence — affects trust)

### Step 5 — Consolidate
Consolidated scenario: **"Change a ride mid-flow"**
- *Sub-scenarios consolidated:* change drop-off pre-assignment · change drop-off post-assignment · change ride type pre-assignment · cancel pre-assignment · cancel post-assignment
- *Context:* user is mid-booking or mid-ride; intent changed or circumstance changed
- *Goal:* update the ride without losing context or fare clarity
- *Action:* one entry point ("Modify ride") that branches by current state
- *Emotion:* anxious ("will I lose my fare estimate? will the driver still come?") → reassured ("the app handled the change cleanly")
- *Why this is the innovation pocket:* most ride apps treat "change" as five separate flows. One consolidated "Modify ride" surface is what differentiates.

## 🛡️ Defends against
See `10_DEFENCE_PITFALLS` for the full list. This phase specifically defends against:

| Pitfall | How this phase defends it |
| :--- | :--- |
| **Happy-path-only coverage** (#5) | the six-tag taxonomy + CRUD coverage check |
| **Generic patterns from reference apps** (#6) | users → experiences ordering and the consolidation move |
| **Effort estimated by screen count** (#7) | counting consolidated scenarios, which then feed `04_WORKFLOWS` (live) for typed-screen effort estimation |
| **Edge cases dropped as engineering problems** (#8) | the Error and External Influence tags being first-class |

## 🔁 Hand-off cues

| Situation | Route to |
| :--- | :--- |
| Prioritised and consolidated scenarios are confirmed for workflow design | `04_WORKFLOWS` (live — sequence stages + estimate effort) |
| Scenarios exist but feel un-prioritised | re-read brief's journey-priority Problem ordering in `02_DESIGN_BRIEF` |
| Consolidation surfaced a new design opportunity | Capture it beside the relevant workflow stage in `04_WORKFLOWS` once the cut line is confirmed. The standalone `05_DPs_AND_DOs` phase is parked. |
| Need to defend why an Edge case is in scope | `10_DEFENCE_PITFALLS` |
