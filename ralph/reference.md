# CAiO Field Reference — Frameworks, Methodologies & Interactions

*The single document to orient anyone in the system. Full detail lives in `frameworks.md` and `methodologies.md`. This is the map.*

---

## The System in One Paragraph

**Frameworks** (F1–F34) structure how you think about any problem — discovery, design, governance, value, improvement. **Methodologies** (M1–M6) are the processes you run when something needs to be fixed or improved. **Agents** are what you build once the frameworks have defined the problem and the authority boundary. The three connect in a closed loop: frameworks design the agent correctly → the agent executes → methodologies fix the agent when it drifts → corrections become new patterns → patterns improve the next agent generation. The loop never closes (F27). That's the design.

---

## Frameworks — Grouped by Purpose

### Group 1: Discovery & Classification
*Use at the start of any engagement to understand the problem space.*

| Framework | What it does | When to reach for it |
|---|---|---|
| **F1** APQC PCF | Process taxonomy — maps any business process to a standard function | Classifying what a client does; finding agent opportunities in process inventory |
| **F2** Industry Verticals | 13 industry sectors with unique process sets, systems, agents | Filtering blueprints; selecting relevant patterns |
| **F3** Capability Types | 6 types of cognitive work an agent can do (monitor/analyze/generate/execute/evaluate/track) | Defining what an agent does before designing it |
| **F5** Company Size Tiers | SMB/MID/ENT — shapes agent complexity, pricing, integration expectation | Filtering blueprints; sizing engagement |
| **F11** Data Readiness | 5-level scale from no data to real-time clean data | Assessing whether a client can run a given agent now |
| **F14** Integration Complexity | T1–T4 tiers from no API to full bidirectional T3 integration | Estimating build cost; sequencing pilot selection |
| **F15** Regulatory Complexity | 1–5 score; 5/5 requires dual approval, audit trail, compliance review | Identifying agents that need special governance |

---

### Group 2: Persona & Feature Design
*Use to go from "who is the user" to "what exactly do we build."*

| Framework | What it does | When to reach for it |
|---|---|---|
| **F12** Stakeholder Personas | Defines the user (role, daily routine, pain points, success metrics) | Starting any dashboard or agent design |
| **F31** Feature Identification Chain | Persona → Questions Asked → JTBDs → Features Required | Translating a persona into a specific dashboard component or agent action |
| **F28** WHY/WHAT/HOW Meta-Framework | Analytical meta-layer: WHY (should anyone care), WHAT (value dimensions), HOW (execution + evidence) | Structuring any discovery conversation, research sprint, or value case |
| **F29** Question-Centric Research | Every finding tagged to a question with decision status | Running structured discovery; knowing which questions are answered vs. open |
| **F6** Feature Library | 18 reusable features (HITL, audit trail, escalation, anomaly detection…) | Selecting features for a blueprint; ensuring nothing is missed |
| **F19** Persona Dashboard Quality | D1–D5 quality dimensions with acceptance criteria | Reviewing a completed dashboard before launch |
| **F21** Dashboard Specification | 5-artifact spec (Persona Brief, JTBDs, Data Contract, Component Palette, Quality Gates) | What a subagent needs before it can build a dashboard autonomously |

**The F12 → F31 → F28 chain:**
```
F12: Define the persona (who they are, what they do)
  ↓
F31: Run the chain — what questions do they ask? what jobs do they have?
  ↓
F28: Structure the discovery — WHY do they care? WHAT do they need? HOW should it work?
  ↓
Feature + agent specification
```

---

### Group 3: Agent Design & Governance
*Use when designing a new agent or reviewing an existing one.*

| Framework | What it does | When to reach for it |
|---|---|---|
| **F4** Authority Levels | LOW/MEDIUM/HIGH — how much human oversight before the agent acts | Every agent action before it's built; enforced in quality_gate.py |
| **F7** Agent Blueprint | Standard specification template for any agent | Designing a new agent; capturing an agent in the registry |
| **F10** Agent Maturity | 5-level maturity (blueprint → scaffolded → sandbox → validated → pilot_ready → production) | Tracking agent progress; deciding what's ready for a client |
| **F17** Responsible AI | 6 pillars (transparency, fairness, accountability, privacy, safety, reliability) | Agent design review; pilot approval gates |
| **F18** Pilot Lifecycle | Structured stages with go/no-go gates for each transition | Running a client pilot; deciding when to advance or halt |
| **F27** Michael Principle | Human unconditionally above Agent Mind; ground truth = user perception; correction cycle never closes | Anytime an agent output overrides or ignores a human correction |
| **F26** Multi-Agent Coordination | 5 topologies (independent parallel / sequential pipeline / supervisory / competitive / collaborative) | Designing systems with multiple agents working together |

**The authority enforcement stack:**
```
F4 (definition) → quality_gate.py (code enforcement) → F27 (human override always wins)
```

---

### Group 4: Value & Business Case
*Use to size, prove, and communicate the value of agents.*

| Framework | What it does | When to reach for it |
|---|---|---|
| **F9** Value Measurement | Primary metric + Sacrificial metric (false-done rate) + ROI calculation | Measuring pilot results; detecting agent drift |
| **F13** ROI Category | Classifies value by type (cost reduction / revenue / risk / compliance / speed) | Structuring the value case for a specific agent |
| **F16** Opportunity Prioritization | 2×2 scoring: value impact × feasibility | Deciding which agent to build first |
| **F30** Incrementality & Overlap | 4-step process to prevent double-counting in value cases | Reviewing any claim of agent value against existing tools |
| **F8** Engagement Model | Discovery → Pilot → Platform commercial stages | Structuring the commercial proposal |
| **F23** Business Model | Maps how the platform generates value for clients | Positioning in sales conversations |
| **F24** Business Model Reinvention | Identifies when an agent changes the client's business model, not just a process | Upselling from process agent to strategic transformation |

**The value discipline chain:**
```
F13 (classify the type of value)
  → F30 (remove overlap with existing tools)
  → F9 (measure it — primary metric + false-done rate)
  → F8 (structure the commercial engagement around it)
```

---

### Group 5: Client Delivery & Scale
*Use when onboarding a client or deploying across multiple personas.*

---

### Group 7: Narrative & Communication
*Use when writing any client-facing copy — pitches, decks, emails, demo scripts.*

| Framework | What it does | When to reach for it |
|---|---|---|
| **F32** StoryBrand | Customer is the hero, you are the guide — never reverse this | Any pitch email, deck opener, portal copy |
| **F33** SCQA | Situation → Complication → Question → Answer — lead with the answer | Executive emails, board slides, consulting narratives |
| **F34** Promised Land | Name the shift → old way fails → new promised land → prove it | Opening a first meeting, platform positioning, Contrato contractor training |
| **M7** Therefore/But | Every narrative beat connects causally — no "and then" | Tightening any paragraph; testing reasoning flow |

**The narrative stack for a cold pitch:**
```
F34 (Promised Land) → set the world context (the shift is happening)
  ↓
F32 (StoryBrand) → centre the customer in that world (they are the hero)
  ↓
F33 (SCQA) → structure the message (answer first, then support)
  ↓
M7 (Therefore/But) → test that every sentence earns its place
```

| Framework | What it does | When to reach for it |
|---|---|---|
| **F20** Client Profile Schema | Standard JSON structure for any client (industry, size, regulatory, integration, agents) | Onboarding a new client; generating their portal |
| **F22** Manufacturing Strategy | MTS/MTO/ETO/JIT distinctions and their agent implications | Any manufacturing client; shapes data model and agent logic |
| **F25** Regulatory Operations | 4 rule types (deterministic / interpretive / mandatory checkpoint / policy) | Designing agents for regulated industries (FS, pharma, public) |

---

### Group 6: Meta & Strategic
*The frameworks that govern the other frameworks.*

| Framework | What it does |
|---|---|
| **F27** Michael Principle | Human unconditionally above Agent Mind. Ground truth = user perception. The correction cycle never closes. |
| **F28** WHY/WHAT/HOW | The analytical meta-layer. Applies to any problem: why does it matter, what are the value dimensions, how do we execute and prove it? |
| **F30** Incrementality & Overlap | Keeps the value case honest. Prevents claiming credit for improvements that would have happened anyway or that other tools already deliver. |

---

## Methodologies — When to Use Each

| Situation | Reach for |
|---|---|
| Something broke — investigate quickly | **M2** 5 Whys |
| Something broke — multiple possible causes | **M3** Fishbone (6D) |
| Something broke — need a fix that won't recur | **M1** RCCA |
| About to launch — assess risks proactively | **M4** FMEA |
| Running monthly/quarterly improvement cycles | **M5** PDCA |
| Agent failed its pilot — structured recovery needed | **M6** DMAIC |

### The CAiO Response Sequence (rising false-done rate)
```
1. M2 (5 Whys)   → find the root cause quickly
2. M1 (RCCA)     → structure the fix; verify it's gone
3. M5 (PDCA)     → standardize into the monthly improvement cycle
4. M4 (FMEA)     → if failure was severe, assess other similar patterns for the same mode
```

### How DMAIC maps to F28
```
Define   → WHY (why does this matter, what's the impact?)
Measure  → WHAT (baseline metrics — where are we now?)
Analyze  → WHAT (root cause — M2 + M3 + M1)
Improve  → HOW (design + test the fix — M4 FMEA on the proposed solution)
Control  → HOW (standardize — pattern registry update + CAiO monitoring)
```

---

## Situational Cross-Reference

### "Starting a new client engagement"
F20 → F28 → F29 → F12 → F31 → F16 → F8
*Profile the client → structure discovery → run research → define personas → derive features → prioritize agents → propose engagement*

### "Designing a new agent"
F3 → F4 → F7 → F11 → F14 → F17 → F18 → M4
*Classify capability → set authority → write blueprint → assess data readiness → assess integration → responsible AI review → pilot lifecycle → FMEA before launch*

### "Building a dashboard"
F12 → F31 → F28 → F21 → F19 → dashboards/COMPONENTS.md
*Persona → feature chain → discovery framing → spec artifacts → quality gates → component palette*

### "An agent is underperforming"
F9 → F27 → M2 → M1 → M5 → patterns/
*Measure false-done rate → confirm human override pattern → 5 Whys root cause → RCCA fix → PDCA standardize → update pattern registry*

### "Sizing the value case"
F13 → F30 → F9 → F16
*Classify value type → remove overlap → define primary + sacrificial metrics → score priority*

### "Presenting to a client exec"
F28 → F8 → F9 → F23
*Frame the WHY/WHAT/HOW → commercial model → measurable ROI → business model narrative*

### "Multiple agents working together"
F26 → F4 → quality_gate.py → pilot-agents/orchestrator.py
*Choose topology → authority boundary per agent → gate enforcement → pipeline runner*

---

## File Map

| What you need | Where it lives |
|---|---|
| Full framework detail (F1–F31) | `ralph/frameworks.md` |
| Full methodology detail (M1–M6) | `ralph/methodologies.md` |
| How the three layers compose | `ralph/system-composition.md` |
| Philosophical architecture (F1-F27) | `ralph/agentic_mind_blueprint.md` |
| Pattern registry (formalized corrections) | `patterns/defaults.json`, `patterns/industries/` |
| Authority gate (F4 at code level) | `pilot-agents/quality_gate.py` |
| Orchestrator pipelines (F26 at code level) | `pilot-agents/orchestrator.py` |
| Dashboard component palette | `dashboards/COMPONENTS.md` |
| Formalization cycle | `whitepaper/practical/formalization-cycle.md` |
| CAiO spec | `whitepaper/practical/caio-spec.md` |
