---
name: goated-research
description: Research hackathons and product opportunities before coding. Learn what the event rewards, what strong builders did well, what real users need, what the sponsor unlocks, what is already crowded, and what can actually be shipped and demonstrated in time.
---

# Goated Research

A reusable research system for hackathons, sponsor challenges, grants, and short product builds.

> **Do not start from a blank page. Do not copy a winner. Build accumulated judgment.**

The goal of research is not only to find an idea. It should make the builder better at spotting good problems, good demos, good scope, and good sponsor fit without always needing someone else's project as a template.

Use the cookbook in this order:

```text
goated_research.md   → What is worth building, and why?
goated_foundation.md → How do we structure and execute it?
goated_benchmark.md  → How strong is the working product?
```

---

# 1. Never start from scratch

Before brainstorming, inspect what already exists:

- official event rules and track requirements;
- sponsor docs, products, SDKs, APIs, examples, and recent launches;
- previous research already done for the current build;
- relevant winner research from similar events;
- lessons already stored in the cookbook;
- known builder limits: time, budget, geography, accounts, hardware, and skill level.

Old research is a **starting advantage**, not a product template.

Every new hackathon research task starts with fresh live research (not model recall): verify rules, current sponsor documentation/releases, existing products/repos, recent entries and winners. Prefer the last 30–90 days and the last 12 months where evidence exists; use older sources when relevant and explain why. Date and link material evidence. Reuse prior findings for context, not as a substitute for checking what changed.

Do not repeat settled research unnecessarily. First ask: **what do we already know, what has changed, and what is still unknown?**

---

# 2. Research must teach, not just recommend

When studying a winner or strong existing build, do not only say what they made.

Explain it in very simple English:

```text
What did they build?
What real problem did it solve?
Who had that problem?
What did the demo actually show?
Why did the sponsor technology matter?
Why did it likely score well?
What did they do better than an average submission?
What is the reusable lesson?
What part should NOT be copied?
```

If the reason they won is not officially stated, say **LIKELY REASON** instead of pretending it is fact.

The user should finish winner research understanding the builder's thinking, not memorizing the builder's product.

### Good winner lesson

> They picked one painful job, made the sponsor technology necessary to finish it, and showed the result happen live. The lesson is to make the sponsor part of the user's outcome, not a logo in the architecture.

### Bad winner lesson

> They built X, so we should build X too.

---

# 3. Use simple English by default

Research is useless if it sounds intelligent but is hard to understand.

Rules:

- use normal words first;
- explain technical terms the first time they matter;
- prefer short sentences;
- explain **what, where, why, and what happens next**;
- do not hide weak thinking behind jargon;
- diagrams should make the flow easier, not more impressive-looking;
- if a sentence can be simpler without losing meaning, simplify it.

Technical depth is welcome when needed, but the main explanation should still be readable by someone learning the space.

---

# 4. Hackathon truth comes first

Before serious ideation, verify:

```text
Organizer and sponsors
Track requirements
Deadline and actual time remaining
Solo/team rules
Prize structure
Judging criteria, if published
Required technology
Required deliverables
Demo/video requirements
Existing-project rules
Geographic restrictions
KYC/account restrictions
Build-period rules
Submission method
Disqualifiers
Available testnet, sandbox, credits, or free tier
```

Geography, KYC, unavailable accounts, waitlists, dead testnets, or private APIs are **hard constraints**, not details to discover after coding.

Mark important findings as:

```text
FACT      — directly supported
INFERENCE — reasoned conclusion
UNKNOWN   — unresolved
BLOCKER   — could kill the build or demo
```

Then answer one sentence:

> **To win this event, a project most likely needs to prove __________.**

---

# 5. Understand what the sponsor wants

Research what the sponsor is actively trying to make developers use or prove.

Look for:

- newly launched products or APIs;
- repeated themes in docs and announcements;
- features the sponsor highlights as important;
- actions the sponsor can visibly measure;
- problems the platform is specifically designed to remove;
- examples the sponsor already gives builders;
- underused features that could unlock a better user workflow.

Ask:

> **What demo would make the sponsor say, “This is a strong reason our technology should exist”?**

Sponsor-native does not mean using every sponsor product. One load-bearing integration is better than five decorative ones.

## Primitive and data anatomy (mandatory before naming products)

Inspect the actual API schemas, SDK interfaces, protocol capabilities, data semantics, and sample outputs. For the most promising 3–5 primitives record:

- exact input/output or enforceable behavior, with a source;
- what difficult work the sponsor has already done for us;
- what raw information or guarantee is available but not yet a useful answer;
- what can be joined, compared, measured, reconciled, proven, prevented, or recovered using it;
- what remains unavailable, uncertain, inferred, stale, or expensive;
- what small experiment establishes access and correctness.

Find the intersection between a newly available capability and an actual neglected problem. Do not merely brainstorm product categories from sponsor marketing, or require unnecessary infrastructure when an upstream service already solves it.

---

# 6. Study winners for patterns, not products

Study roughly 3–10 relevant winners or strong submissions when enough evidence exists.

Prefer:

1. same event or same track;
2. previous seasons;
3. similar sponsor technology;
4. similar type of user or workflow;
5. similar short build period.

For each one, write a short learning card:

```text
BUILD
One sentence describing what happened.

PROBLEM
The real pain it addressed.

DEMO
The visible moment judges could understand.

WHY IT LIKELY WON
Tie this to the rubric, sponsor goals, completion, novelty, usefulness, or proof.

WHAT THEY DID WELL
The strongest product/build decision.

REUSABLE LESSON
A principle we can carry into unrelated builds.

DO NOT COPY
The domain-specific product, branding, or implementation that should stay theirs.
```

When a public repo exists, inspect the core implementation, not just the README: identify inputs, transformation, rules, exclusions, outputs, tests and real integration versus claims. Give the repo/commit and distinguish code inspected from software executed. Identify the exact insight that produced new user value from the sponsor's raw capability, and separate it from the product's domain and branding.

After studying several, summarize the repeated patterns. Those patterns are more valuable than any single winner.

---

# 7. Build the builder's intuition

After winner research, always add a short section called:

## What this teaches us

It should contain 3–7 plain-English principles such as:

- strong demos show a real state change, not just a dashboard;
- one painful workflow can beat a broad platform;
- a sponsor integration is strongest when removing it breaks the product;
- judges can understand a concrete user problem faster than an architecture story;
- real proof beats a large roadmap;
- a narrow finished product often beats a clever unfinished one.

Do not make these generic motivational quotes. Each lesson must come from evidence in the research.

The purpose is to improve future judgment so ideation gets better over time.

---

# 8. Look for real-world jobs, not technology demos

Before accepting an idea, answer:

```text
WHO has the problem?
WHAT are they trying to get done?
WHAT is painful, slow, expensive, risky, or repetitive today?
WHAT do they currently do instead?
WHY is this worth automating or improving?
WHAT visible result proves the problem was solved?
WHY does this sponsor make the result easier or newly possible?
```

A weak idea often starts with:

> “What can we do with this API?”

A stronger idea often starts with:

> “Who already has a painful job that this API can finally make much easier?”

### Real-world problem filter

An idea gets stronger when several are true:

- the task already happens in real life;
- somebody currently spends time, money, attention, or trust doing it;
- failure has a visible cost;
- the product completes an action, not only gives advice;
- the end result can be shown in under 90 seconds;
- the sponsor technology is naturally part of completing the job.

Do not force every project into finance, agents, DeFi, infrastructure, or dashboards just because the sponsor lives in that ecosystem.

---

# 9. Find negative space

Research what is already crowded.

Look for repeated submissions such as:

```text
generic chatbot
generic trading agent
signal bot
portfolio dashboard
risk score
prediction market clone
AI wrapper around one API call
generic analytics dashboard
```

A common category is not automatically bad. It needs a sharp difference in:

- user;
- moment;
- workflow;
- mechanism;
- distribution;
- business model;
- data advantage;
- sponsor-native capability;
- demo.

Ask:

> **What useful job is everyone ignoring because they are busy building the obvious thing?**

---

# 10. Generate ideas from lessons, not copies

After research, combine reusable principles with unmet problems.

Do not transform:

```text
Winner built invoice agent → build another invoice agent
```

Instead transform:

```text
Lesson: agent finishes a real business workflow
+
Lesson: payment is the visible proof
+
Unserved problem: another workflow with painful manual settlement
+
Sponsor capability: programmatic payment
=
new direction
```

Useful idea lenses:

```text
USERS
consumer · household · creator · freelancer · small business · operator
developer · community · institution · agent

JOBS
pay · collect · verify · schedule · compare · buy · sell · reimburse
coordinate · monitor · recover · approve · deliver · settle · report

MOMENTS
recurring chore · urgent one-shot · before purchase · after delivery
monthly payment · failure/recovery · handoff · approval · deadline

PRODUCT SHAPES
consumer utility · vertical workflow · automation · marketplace
developer tool · infrastructure primitive · agent-native service
```

## Insight-first ideation (required)

For every shortlisted direction, articulate the overlooked question **before** describing the app. Ask what a user wrongly assumes, cannot calculate reliably, cannot verify, cannot enforce, or cannot recover today. Look at the actual available data/guarantees and find a missing transformation—not a new skin for existing functionality.

```text
Common assumption or broken workflow
→ specific counterexample / missing information
→ exact sponsor primitive or data field that makes a solution possible
→ our non-obvious mechanism (algorithm, invariant, comparison, or state transition)
→ a new answer or action that was previously difficult
→ concrete observable consequence for a real user
→ evidence, limitation and smallest falsification test
```

Try contrasting lenses: hidden dependencies, redundancy, mismatched representations, time/order, thresholds, failure recovery, independent evidence, incentives and incorrect aggregation. These are prompts, not mandatory features or a requirement to build an analytics product. Borrow reasoning patterns, never the winner's problem, mechanism, or branding wholesale.

**Rejection gate.** Discard an idea if the sponsor's standard product or a basic API wrapper already does the core job; if changing the label or audience is the only novelty; if a comparable product already implements the same mechanism without a meaningful unresolved gap; or if its novelty relies on speculative claims, unavailable data, or a polished UI. Search competitors by mechanism and workflow, not just project name, including recent hackathon submissions and GitHub. Identify the nearest alternative, compare precise behavior, and state what is genuinely uncertain. Do not claim global novelty from a few searches.

Generate **3–5 serious directions**, not 30 filler ideas. Record rejected directions and the reason briefly; if none pass the gate, report the missing evidence and research further rather than padding the list.

---

# 11. Demo first

Before selecting an idea, describe the demo in plain English.

A strong demo usually has:

```text
1. Real situation
2. Real input
3. Product makes a meaningful decision or action
4. Sponsor technology does something necessary
5. Visible result
```

Example shape:

```text
User gives task
→ system understands it
→ system uses sponsor capability
→ something real changes
→ result is verified
```

Ask:

- can a judge understand the problem in 10 seconds?
- is there one memorable moment?
- does something actually happen?
- can we prove it happened?
- can the whole path be shown in 60–90 seconds?

If the impressive part exists only in the roadmap, the idea is weak.

---

# 12. Time and complexity are first-class constraints

The shorter the deadline, the more aggressively scope must shrink.

For a very short build, prefer:

```text
one core user
one main workflow
one killer demo
one or two essential integrations
one real success path
one important failure path
```

Avoid adding infrastructure because it sounds professional.

Every extra service, chain, model, contract, database, queue, or agent must answer:

> **What user value, demo value, or rubric value does this buy us today?**

If the answer is weak, remove it.

---

# 13. Dependency check before coding

For every required external dependency ask:

```text
Can we access it from the builder's location?
Does it require KYC?
Does it require a special account?
Does it require approval or a waitlist?
Can we test it right now?
Is there a sandbox/testnet?
What does it cost?
What permissions are needed?
Can the exact action needed for the demo be performed?
What happens if it fails during the demo?
```

A beautiful idea that the builder cannot access is not the right deadline bet.

Kill or pivot early when the core dependency is unavailable.

---

# 14. Rank ideas by risk-adjusted strength

For each serious direction, score 1–5:

| Dimension | Question |
|---|---|
| Real problem | Does somebody clearly need this? |
| User clarity | Can the user and job be explained in one sentence? |
| Sponsor fit | Is sponsor technology necessary? |
| Differentiation | Is the wedge concrete? |
| Buildability | Can the core be finished in time? |
| Demo strength | Can the value be shown for real? |
| Access safety | Can we actually use every critical dependency? |
| Rubric leverage | Does it attack what judges care about? |

Also record:

```text
Fatal blocker: YES / NO
Complexity: LOW / MEDIUM / HIGH
```

Do not call all ideas good. Pick the strongest risk-adjusted bet.

---

# 15. P0 checks before a full build

Before building the whole product, prove the riskiest assumption with the smallest experiment possible.

Examples:

- make one real API call;
- authenticate successfully;
- execute one sandbox transaction;
- read one real data source;
- deploy one tiny contract;
- prove one document/model transformation;
- test the required account permissions;
- prove the builder's region can access the required service.

Only after the dangerous assumption survives should serious implementation begin.

---

# 16. Do not overcomplicate the repository

Research should not produce a forest of files.

When the user decides to build, hand off only the information needed to execute.

For a short hackathon, a strong minimum is often:

```text
README.md          → what / why / demo / setup
AGENTS.md          → how coding agents should work
PROJECT_STATE.md   → what works right now / blockers / next step
current-sprint.md  → the small list of work that matters now
```

Add architecture, security, research, decisions, or testing files only when they carry information that would otherwise be lost or cause mistakes.

**The repo is for building the product, not proving that we know project-management vocabulary.**

Notion or another human dashboard may track the high-level project. GitHub should remain the technical source of truth without becoming documentation theatre.

---

# 17. Output contract

When asked to research what to build, return this shape in simple English:

```markdown
# What the hackathon actually wants
Rules, deadline, track, sponsor requirements, restrictions, judging criteria.

# What the sponsor is trying to prove
Plain-English explanation.

# What strong builders did
3–10 short learning cards:
- what they built
- real problem
- demo
- why it likely won
- what they did well
- reusable lesson
- what not to copy

# What this teaches us
3–7 evidence-based builder lessons.

# What is already crowded
Obvious/common submissions and why they are weak unless differentiated.

# Real problems worth exploring
Problem spaces and ignored workflows, not copied products.

# 3–5 serious directions
For each:
- who it is for
- real problem
- what happens
- sponsor role
- the overlooked question or counterexample
- exact new mechanism, its input/output, and what sponsor removal breaks
- nearest existing alternative, source, and concrete difference
- what evidence would disprove the thesis; limits and uncertainty
- 60–90 second demo
- what we need to plug into and why
- biggest blocker
- time/complexity

# Best direction
Pick one and explain why.

# What could kill it
Region, KYC, APIs, accounts, data, cost, time, or demo risk.

# First test before coding
The smallest real experiment that proves the idea is viable.
```

Do not start a repository unless the user asks.

Do not turn research into a wall of buzzwords.

Do not give a list of winners without explaining what the builder should learn from them.

Do not use winners as idea templates.

---

# Invocation examples

```text
Use goated_research.md for this hackathon. Do not start from scratch: use previous relevant research and cookbook lessons first, then verify what changed. Study comparable winners to teach me what they did well and why they likely won, not so we can copy them. Explain everything in simple English. Find real-world problems, check sponsor fit, restrictions, access, buildability, and demoability, then give me 3–5 serious directions and pick the strongest one.
```

```text
Use goated_research.md to pressure-test this idea. Tell me the real user problem, what we plug into and why, whether the builder can actually access every dependency, the exact 60–90 second demo, what already exists, what lesson we can borrow without copying, and the smallest test we should run before building.
```

> **Research should compound into better judgment. The goal is not to need more examples forever; the goal is to learn how to see what makes a strong build.**