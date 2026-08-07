# 04_WORKFLOWS

> **Source note.** This module is built from the IdX study guide (Forge Evolution Draft, **Part 3 — Interaction Design Workflows**). Unlike `02` and `03`, Part 3 is study-guide prose, not a transcribed debrief — so there are **no verbatim mentor quotes** to preserve here. Principles are paraphrased from the guide, not attributed as spoken quotes.

## 🎯 Verdict
A Workflow is the **logical sequence of actions** a user takes to reach a goal — mapped **before any UI is imagined**. Its job is to make effort, complexity, and paths visible early. Build it from a consolidated scenario, sequence the stages with strict numbering, connect them through the actual CTAs, describe each screen by *what the user does* (never by UI parts), plan every error, and critique it in scenario-specific terms. The output is a measurable, defensible blueprint — not a picture of screens.

## 📖 Introduction
A workflow is the **logical sequence of actions a user performs to reach a goal**. At this stage you are *not imagining any UI* — you are mapping functional use cases only. This is the phase that turns abstract scenarios into structural logic, system complexity, and *measurable* design effort. It exists to do four jobs:
- **Design the flow** — establish the step-by-step journey the user takes.
- **Measure effort** — calculate design and engineering effort *before* any UI work begins.
- **Map complexity** — see exactly which screens carry the most weight, and plan for it.
- **Plan paths** — strategise both the happy paths and the alternative / error paths.

The restaurant analogy below makes the core mindset concrete: there is no single "correct" workflow — only the right one for *this* user and *this* business.

## 📐 Scaffolding

| Field | Detail |
| :--- | :--- |
| 📥 Inputs | a prioritised + consolidated scenario from `03_SCENARIO_MAP` · the brief's User/Business goals from `02_DESIGN_BRIEF` |
| 📤 Output | a staged workflow with User + Business goals, numbered screens/stages, CTA connections, screen goals + descriptions, error states, a pros/cons critique, an effort-metrics snapshot, and embedded DPs / DOs / RQs |
| ✅ Entry criteria | at least one consolidated scenario exists and is prioritised |
| 🔁 Exit criteria | every stage has a goal + description · every connection starts from a CTA · every error has a recovery path · effort is counted · the critique is scenario-specific |
| ⏱️ When | after scenario consolidation, before any UI / visual design |
| 👍 Do | map function not form · number screens strictly · start arrows from CTAs · describe what the user *does* · count effort in screens/hours · critique against this exact scenario |
| 👎 Don't | imagine UI elements · name UI parts in descriptions · start arrows from the screen box · estimate effort by gut · write generic critiques ("not intuitive") |

## 🧩 Concept — the 6-step workflow framework
A gold-standard workflow shows **how a system works, why it works that way, and how much effort it takes to build**. Six components, in order.

### Step 1 — Define the scenario and the two goals
Start from the **consolidated scenario** (`03`). From it, state two distinct goals:
- **User Goal** — what you want the *user* to achieve (e.g. *"book a convenient, affordable cab and reach the destination stress-free and on time"*).
- **Business Goal** — what you want the *business* to achieve through this flow (e.g. *"increase web ride-conversions and build loyalty with a reliable alternative to the app"*).

### Step 2 — Logical sequence + naming conventions
Map the flow of **stages** (use "stage", not "screen", because some interactions are not a traditional screen). Apply strict, absolute numbering so complexity and effort become countable:
- **Unique Screens — `1.0`, `2.0`, `3.0`** — heavy-duty screens addressing a substantial goal. Significant design effort (**~4–8 hours each**). Example: `2.0 Search Results` (filters, sorting, cards, data instances).
- **Subscreens — `1.1`, `1.2`, `2.1`** — minor updates *within* a unique screen, sharing its core goal, light effort. Example: *"filters open and applied"* on a results screen.

### Step 3 — Connections via primary actions (CTAs)
Connections show how the user moves from one stage to the next.
- **The strict rule:** a connection arrow **never starts from the screen box.** It starts from the **specific CTA** the user clicks.
- Example: the arrow starts at the *"Request Now"* button on the Home screen and points to *"Register / Login"*.

### Step 4 — Screen goals and descriptions
For every stage, document its purpose and what happens.
- **Screen Goal** — what the user achieves *on this step* (e.g. Homepage: *"build credibility and persuade the user to take the right action for their need"*).
- **Description** — a bulleted list of what the user can do and what happens next.
- **The anti-pattern rule (load-bearing):** descriptions must **not** name UI specs (colour, height) or UI patterns (header, checkbox, input field). Describe the *intent*, leave the *form* to the UI phase — this keeps the workflow "light on the mind".

| ❌ Incorrect (names UI) | ✅ Correct (names intent) |
| :--- | :--- |
| "Two input fields with a border and a logo on top" | "User can enter their credentials like email ID and password" |

### Step 5 — Identify error states
Plan for every error a connection can produce.
- **Numbering:** errors are numbered **sequentially across the whole flow** — `Er.1`, `Er.2` — and do *not* distinguish unique vs subscreen.
- **Resolution rule:** write exactly what the user can *do* at the error. Example (location not found): *"User learns the entered location isn't found. User can enter another location. User can choose the location on the map."*

### Step 6 — Pros and cons (critique)
Evaluate the flow by writing its pros and cons.
- **The rule:** critiques must be **hyper-specific to this scenario** — never generic. Avoid *"this isn't intuitive."* Ask instead: are there functional loopholes? Will the user hit a problem in *this* flow? Is this the most efficient path for *this* defined scenario?

## ❓ Embedded strategic questions — DPs · DOs · RQs
A gold-standard workflow embeds three kinds of question **directly beneath the relevant stage**, to feed later UI ideation. (The standalone DPs & DOs phase, `05`, is now **partially live** — its DP/DO core is sourced from here; Design Outcome and reframing remain its parked v2.0 frontier.)

| Tag | Name | Shape | Example |
| :--- | :--- | :--- | :--- |
| **DP** | Design Problem | "How Might We…" (HMW) | *"HMW help the patient quickly find a doctor when they have no idea what the health issue is?"* |
| **DO** | Design Opportunity | "What If…" | *"What if the patient can plan multiple bookings at once?"* |
| **RQ** | Research Question | an unknown to investigate | *"What is the minimum information required from the patient to perform the diagnosis?"* |

## 🧮 Effort-metrics snapshot
Because screens are now numbered and typed, effort is **counted, not guessed**. Track the tally at the top of the workflow, e.g.: **07 Unique Screens · 01 Subscreen · 01 Pop-up · 02 Error States = 11 Total Screens.** This count is what makes the estimate defensible to stakeholders.

## 🧠 Logic — why the workflow is shaped this way
- **Why map function before form?** Imagining UI early hides complexity and locks decisions before they're understood. Function-first keeps the flow honest and the effort visible.
- **Why strict numbering?** Numbers turn a flow into a count. A count turns "this feels big" into "11 screens, 7 of them heavy" — an estimate you can defend.
- **Why arrows from the CTA, not the box?** The CTA is the actual decision point. An arrow from the box hides *what the user pressed to move* — and that is exactly the interaction you're designing.
- **Why ban UI words in descriptions?** Because "input field vs selector" is a UI decision. Deciding it inside the workflow collapses two phases into one and removes the option to choose better later.
- **Why critique against this exact scenario?** Generic critique ("not intuitive") defends nothing in a review. Scenario-specific critique ("a user changing drop-off post-assignment loses their fare estimate here") names a real, fixable gap.

## 🍔 Anchor analogy — the restaurant (context decides the flow)
There is **no single correct workflow** — context decides:
- **Fast-food model:** order → pay upfront → receive food. Good for the business (money secured, less staff reliance), less convenient for the user. Fits a limited, standard menu.
- **Fine-dining model:** order → served → eat → pay. Good for the user (premium, order anytime), a business risk (walk-outs). Fits premium, varied, high-care experiences.
- **Takeaway:** the same task supports opposite flows. Tailor the workflow to *this* user and *this* business — neither model is universally right.

## 🎬 Worked example — the "Gold Standard" symptom-to-booking flow
**Scenario:** Gina Grant (41) is worried about her 14-year-old daughter Kady (unusual thirst, numbness for a week). She uses the clinic's online assessment, realises it may be diabetes, and plans a doctor visit.
- **User Goal:** identify the medical problem, its severity, and plan next steps.
- **Business Goal:** build trust by making the patient aware of the problem and directing them to a cure.
- **Effort snapshot:** 07 Unique · 01 Sub · 01 Pop-up · 02 Errors = **11 screens**.

**The flow (each connection fires from a named CTA):**

| Stage | CTA clicked → |
| :--- | :--- |
| `1.0` Homepage | *"Check my symptoms"* |
| `2.0` Symptom checker | *"Next"* |
| `3.0` Symptom results | *"Choose this"* |
| `4.0` List of doctors | *"Proceed"* |
| `Pu.1` Login / Signup | *"Send OTP"* → *"Done"* |
| `5.0` Appointment details | *"Proceed"* |
| `6.0` Payment | *"Skip payment & confirm booking"* |
| `7.0` Appointment summary | *"Back to home"* |
| `1.0` Homepage (after login) | — |

**Embedded questions (sample):** DP — *"HMW help the patient understand certain questions?"* · DO — *"What if the system can triage the patient's condition?"* · RQ — *"How does a doctor decide and predict the right health problem while diagnosing?"*

## 🛡️ Defends against
See `10_DEFENCE_PITFALLS` for the full list. This phase specifically defends against:

| Pitfall | How this phase defends it |
| :--- | :--- |
| **Effort estimated by screen count, not complexity** (#7) | typed numbering (Unique vs Subscreen) + the hours band + the effort snapshot |
| **Static screens presented in place of interaction models** | mapping function-first and connecting via CTAs (full defence shared with `06`, parked) |
| **Generic rationales** (#3) | the scenario-specific pros/cons critique |

## 🔁 Hand-off cues

| Situation | Route to |
| :--- | :--- |
| Workflow built and effort counted | UI / visual design (out of this chassis's scope) |
| Workflow keeps changing shape | the consolidated scenario was unstable; return to `03_SCENARIO_MAP` |
| Critique exposed a reframing opportunity | `05_DPs_AND_DOs` (🟡 Partially Live; DP/DO core captured inline here, reframing engine parked for v2.0) |
| Need to defend a workflow decision | `10_DEFENCE_PITFALLS` |
