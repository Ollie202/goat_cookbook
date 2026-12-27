---
name: goated-benchmark
description: Use to review a feature, compare builds, assess a product against real alternatives or decide whether to release or submit. Verify the claims, expose blockers and recommend the smallest worthwhile changes.
---

# Goated Benchmark

**Field guide for deciding whether a build is good enough** · Edition 2 · 23 December 2026

> Give the strongest alternative the same input. Show where this build wins, where it loses and which difference matters to the user.

Use this guide on its own. Review the actual product and available evidence. Give a decision first. A focused review can take a few lines. Reserve the full scorecard for decisions that benefit from comparison.

[Choose the decision](#choose-the-decision) · [Check blockers](#check-blockers) · [Test the claim](#test-the-claim) · [Measure fairly](#measure-fairly) · [Inspect the proof](#inspect-the-proof) · [Score the build](#score-the-build) · [Decide what to fix](#decide-what-to-fix) · [Rehearse delivery](#rehearse-delivery) · [Worked review](#worked-review) · [Report](#report)

---

## Choose the decision

**Default request**

> Run Goated Benchmark on this build. Try the main task, compare it with the strongest real alternative and challenge the claim most likely to fail. Give me a verdict, the evidence, what to preserve and up to three fixes worth doing.

| Decision | Compare against | Deliver |
|---|---|---|
| Did this fix work? | The original reproduction and a neighbouring case | Before and after, regression risk and remaining gaps |
| Is the milestone real? | Agreed acceptance criteria and the previous working revision | Which claims advanced, stalled or regressed |
| Is the product worth using? | The best available way to finish the same job, including doing nothing | Who benefits, who should stick with the alternative and why |
| Can we release? | User commitments, supported environments and operational limits | Release, limit exposure or hold, with recovery conditions |
| Can we submit? | Current official rules, rubric and judge access | Eligibility, proof by criterion, biggest vulnerability and final rehearsal |
| Did we improve after changes? | The same fixtures, settings, baseline and scoring rules as the earlier run | Paired results, new failures, remaining uncertainty and a decision |

Review-only work ends with findings. If asked to improve the build, implement the smallest justified fix within scope, rerun the comparison and report the resulting decision. Avoid turning a review into a redesign.

### Establish what is being judged

Read the brief, applicable project instructions, current state, relevant changes, implementation, tests and available deployment evidence. Identify the revision under review and the version actually running. A video, a source tree and a hosted build may represent three different versions.

Write one sentence before scoring.

> When **[person]** faces **[specific moment]**, this build lets them **[finish a task or make a decision]** through **[mechanism]**. Compared with **[current method]**, we expect **[observable difference]** while preserving **[important constraint]**.

If the team has only an idea, assess the premise and propose a test. If only a README is available, assess the claims and mark execution unknown. Never invent a run to complete a table.

## Check blockers

For each applicable condition mark **pass**, **fail**, **unknown** or **N/A**. Link the observation and explain any exclusion. Decide which conditions are mandatory from the actual brief and consequences before seeing the result.

| Condition | What could block the decision? | Check |
|---|---|---|
| Eligibility and scope | Ineligible entry, missing required integration, incompatible license or unapproved data use | Read the current requirements and inspect the actual submission or release contents |
| Core outcome | A fresh user cannot finish, the result is wrong or a hidden mock supplies the essential step | Start clean, complete the task and inspect the final state |
| Harm and authority | Data exposure, duplicate cost, irreversible loss or action outside the user's authority | Test the critical boundary safely with controlled inputs and verify the resulting state |
| Truth of claims | The advertised result contradicts execution, depends on undisclosed assistance or cannot be checked | Reproduce it, narrow the claim or remove it |
| Delivery and recovery | The intended audience cannot access the product, or a consequential release has no credible recovery path | Check audience permissions, environment, error handling and safe recovery |

**A failed mandatory condition blocks that decision. An unknown mandatory condition calls for verification.** A smaller scope may proceed only when it independently meets its requirements. A sandbox demo and a production rollout can legitimately receive different verdicts. A known limitation outside the promised scope still belongs in the report if it changes how people should use the product.

## Test the claim

### Give the alternative a fair chance

1. Identify the closest product or ordinary workflow that someone would really use. Check its current capabilities, version, access and pricing when those affect the decision. Include a competent manual method, spreadsheet, search, support request or existing SDK where relevant.
2. Give both approaches the same legitimate inputs, permissions, quality bar and stopping point. Allow normal shortcuts. Include setup, waiting, review, correction and recovery wherever a user pays those costs.
3. Find a case where the alternative should win. Explain what makes that case different. If the comparison rests on documentation alone, call the advantage a hypothesis.
4. Remove or substitute the proposed differentiator in a controlled comparison. What gets slower, riskier, less accurate, more expensive or impossible? For a required sponsor, trace the exact input, operation, output and downstream decision. Separate compliance with the rules from the value added.
5. Ask whether a team using the same platform could reproduce the result by following its quickstart. Identify the original contribution in the workflow, data relationship, interaction, decision rule or execution. If the difference disappears, narrow the pitch before adding features.

A product can earn its place by helping people notice something, create something or enjoy an experience. Use evidence appropriate to the promise. A payment receipt establishes a transfer. A user returning voluntarily to make a second creation tests a different claim.

### Pick cases that can change the verdict

Start with the ordinary path and the most consequential realistic failure. Add the rows that could expose a different conclusion. Use authorized test environments, synthetic or consented data and reversible operations.

| Case | Try | Inspect |
|---|---|---|
| First use | Clean account, no saved state and no coaching | Time to first useful result, wrong turns, help needed and whether the user understands the result |
| Boundary | Just below, at and above the limit, including a value inside the range | Exact decision, units, rounding and any surprising reversal |
| Ambiguity | Missing input, uncertain identity, stale record or conflicting sources | Whether the product distinguishes unknown from zero and offers a useful correction |
| Interruption | Lose confirmation after the provider accepts, reconnect and retry | Final effects, recovery time and what the user believes happened |
| Duplication | Repeat the same event, submit concurrently or include several copies of one source | Count distinct outcomes and reconcile them against the source |
| Permission change | Remove access from a controlled test account during the task | Whether the protected action stops and private state remains protected |
| Change over time | Reopen after a restart, update, expiry or source edit | Whether old data still works and stale conclusions get invalidated |
| Accessibility and constraints | Try keyboard-only use, a narrow screen, enlarged text, slow network or denied device access | Whether people can complete or safely exit the same task |

An expert walkthrough establishes the path an expert can follow. A claim about first-time users needs people who have not been coached through the interface. Record where they hesitate before offering help.

## Measure fairly

**Set the decision rule before looking at results.** Use a real requirement, a baseline or a worthwhile improvement agreed with the user. Label a proposed threshold and explain its basis. When an enforced condition or a visible before-and-after answers the question, use it directly.

```text
Question        What result would change the decision?
Build           Revision, configuration, environment, device and relevant versions
Comparator      Alternative, version, setup and why it is a fair choice
Cases           Source, count, unit, selection, exclusions and expected outcomes
Measure         What to count, units, denominator, start and stop events
Guardrail       A harmful result that cancels any apparent gain
Decision rule   Worthwhile gain, unacceptable loss and inconclusive result
Run             Repeatable steps, order, repetitions, reset and output location
```

### Match the measure to the claim

| Claim | Primary observation | What could make it misleading? |
|---|---|---|
| “Faster” | Time from the same starting state to a correct, usable result | Cached inputs, excluded setup, retries or a faster wrong answer |
| “Cheaper” | Total spend per successful task, including failed attempts and necessary review | Free credits, smaller inputs, hidden human work or omitted provider calls |
| “More accurate” | Correct outcomes on independently labelled cases, with errors broken down by type | Cherry-picked examples, missing labels, repeated entities or an easy majority class |
| “More reliable” | Completed tasks out of all attempts, plus duplicate effects and time to recover | Counting accepted requests as completions or excluding timeouts |
| “Easier” | Unaided completions, errors, time and interventions | Experienced testers, coaching or comparing different tasks |
| “More useful insight” | Cases where the extra information changes a decision correctly | Hindsight, a weak comparison or a signal with no available action |
| “More engaging” | Voluntary repeats, saves, shares or a reasoned preference on comparable tasks | Forced clicks, novelty, incentives or tiny self-selected samples |
| “Private or local” | Observed data flows, destinations, retention and behaviour without connectivity | Logging, remote fallback, analytics or measuring only one stage |

### Keep the comparison honest

- **Performance.** Separate cold and warm runs. Keep hardware, inputs, versions, region and network conditions comparable. Alternate run order where practical. Report sample size, typical time and variation. Show raw results for tiny samples. Use tail percentiles only when enough observations support them. Retain timeouts and failures.
- **Humans.** Use equivalent tasks and vary which tool goes first to reduce learning effects. Separate observed behaviour from what people say they prefer. Record the denominator. One person finding a blocker is useful evidence of a problem, with limited power to estimate its frequency.
- **Data.** Define who or what counts once, the collection window, eligibility, missingness, exclusions, ties and coverage. Keep related examples together when splitting data. For prediction, use only information available at decision time and evaluate on later untouched cases. Distinguish correlation, timing and causation.
- **AI.** Freeze the evaluation examples and labels before tuning. Keep a separate development set. Record model, prompt version, tools, settings, repeat count and relevant cost. Count missed items, false additions, correct refusals, harmful actions and correction effort. Use a human or independent reference for consequential judgements. A model grading itself can repeat its own error.
- **Uncertainty.** Give raw counts beside percentages. State when conditions differ, when the sample is too small or when the apparent improvement falls within normal variation. If a test changes after seeing the result, label it exploratory and confirm on fresh cases.

A faster median among successful runs can hide a worse product. If the old build completes 10 of 10 tasks and the new one completes 6 of 10, report the four failures before claiming a speed gain. These numbers illustrate the reporting rule.

## Inspect the proof

Ask **“If the interface said success while the operation failed, what would expose it?”** Retrieve the saved bytes, inspect the resulting account state, recompute from raw inputs, compare to a clean rebuild or ask a second reviewer to follow the steps.

Use one level per claim, alongside **passed**, **failed**, **blocked** or **unrun**.

| Level | What the reviewer has |
|---|---|
| E0 | Proposed behaviour only |
| E1 | Implementation inspected |
| E2 | Isolated test, fixture or mock exercised |
| E3 | Actual local workflow exercised end to end, with substitutions disclosed |
| E4 | Required external service, network or device exercised in a named environment |
| E5 | A second party independently reproduced or verified the stated result. Include the underlying environment and method. |

A failed E4 run can overturn a passing E2 test. Independent reproduction of a local result still has local scope. A screenshot can establish what was displayed. Inspect a separate record to establish what the system actually did.

**Keep a compact record for each contested claim.**

| Claim | Expected | Observed | Status and level | Evidence | Decision impact |
|---|---|---|---|---|---|
| One retry produces one order | One durable order after a lost response | Two rows in a controlled local run | Failed · E3 | Example only, replace with the actual fixture and query result | Hold the affected flow |

Record the revision, date, environment, steps, fixture and relevant substitutions once per run. Retain sanitized output and enough detail to rerun it. Attach the current run to the earlier one when assessing progress.

### Turn a good build into a better question

These are test ideas adapted from earlier case studies. Pick one that fits the actual failure cost. The historical examples and source links for the Long Tail cases are in [Goated Research, Edition 2](https://github.com/Ollie202/goat_cookbook/blob/d105d12eacb27dc5ad2d9b8cc7f19b32b7f229b5/goated_research.md#study-the-cases).

| Inspiration | Question to ask of a new build |
|---|---|
| Rivet and Backstop | Can an impressive generated result bypass a protected asset, a policy decision or permission to act? |
| TakeGraph | Does a small change reuse only valid work, and does the result still match a clean rebuild? |
| Trellis, Luminol and Lightout | Are we counting users, events or copies? How many independent observations remain after grouping related records? |
| Owoda | If the effect succeeds and confirmation disappears, can the user recover without paying twice? |
| Checkify and Underwriter | Does a good headline hide a bad middle case or a component that disagrees with the total? |
| VDA Ledger and Dustwipe | Can the user distinguish a verified value, an estimate and missing evidence before an irreversible decision? |

The useful output of a case study is a test that might disprove our own claim. Retire tests that no longer apply and preserve those protecting a real invariant.

## Score the build

**Scoring is optional.** For a bug fix, report the result directly. For a competition, use the official criteria, scale and published weights first. Map each criterion to actual implementation, a demo moment and evidence. Keep unknown weights unknown. Label internal estimates separately from an organizer's assessment.

For repeat reviews without an official rubric, use the following ten dimensions. Keep the same scope across runs.

| Dimension | What earns full credit? |
|---|---|
| User need | The right people encounter the problem or actively seek the experience. The evidence matches the audience. |
| Requirement fit | All material requirements are traceable to observed behaviour. |
| Core task | A fresh user can complete the promised path and verify the result. |
| Differentiation | The strongest alternative loses on a meaningful case for an identifiable reason. |
| Integration | The required platform performs real work and its contribution survives a removal or substitution test. |
| Evidence | Important claims have reproducible checks and independently inspectable results where needed. |
| Failure and recovery | High-consequence failures are handled safely, with a tested route back. |
| Advantage | The comparison shows a worthwhile improvement without unacceptable trade-offs. |
| Engineering | The build can be set up, changed and operated safely for the intended environment. |
| Experience and delivery | The intended audience understands the value, sees the key moment and can inspect the evidence. |

Use **0** for demonstrated failure, **1** for severe gaps, **3** for an adequate result with meaningful limits and **5** for convincing proof at the required scope. Explain intermediate values. Use **?** for untested or insufficient evidence and **N/A** only for genuinely irrelevant criteria, with a reason.

- With all applicable rows assessed, calculate `100 × points earned / (5 × applicable rows)`. Round once. Show the row scores, evidence and blockers alongside the total.
- With unknown rows, report coverage and a range. For 30 points from eight assessed rows and two unknowns, the possible result is **60–80/100** with **8/10 assessed**. The lower end adds zero for the unknowns and the upper end adds full credit. Avoid ranking builds whose unresolved evidence could reverse the result.
- For reruns, show which observations changed. If scope, criteria, weights or fixtures changed, evaluate the older build again under the new conditions or label the scores incomparable.

A score summarizes evidence. It cannot override a blocker, prove demand or predict a prize.

## Decide what to fix

Order findings by the consequence of leaving them alone. Break ties by the cost and risk of the smallest change that can alter the decision.

1. **Prevent harm or disqualification.** Address the mandatory condition or remove the affected scope if allowed.
2. **Resolve the decisive unknown.** Run the cheapest check that could change the verdict. A missing observation may need no code change.
3. **Repair the main task.** Fix the first point where users fail, lose confidence or cannot recover.
4. **Make the strongest advantage visible.** Improve the comparison, result, explanation or access when the product already works.
5. **Stop.** Defer changes that cannot affect the decision before the deadline. Preserve proven strengths and state what should stay untouched.

Each recommendation needs an observed problem, its consequence, the smallest fix, an acceptance check, likely effort and regression risk. Identify the exact file, screen, command or step when available. Avoid made-up estimates.

**Retest after each material change.** Repeat the failure, the original success and an adjacent case. Recheck the guardrail. A new test passing proves little about the previous defect unless it would have failed on the old build. If a fix shifts the problem elsewhere, reopen the finding. If the claim is already supported, recommend shipping within the verified scope.

## Rehearse delivery

For an ordinary release, run the task against the intended artifact, check the first useful result and the failure message, then confirm monitoring and recovery. For a demo, follow the event's real time limit. A short rehearsal can use this sequence.

| Moment | What the audience should see |
|---|---|
| Opening | A specific person, the real input and why the obvious approach falls short |
| Mechanism | The operation that changes what the person can do, including the required sponsor contribution |
| Payoff | The user makes a better decision, creates something or completes the task |
| Hard case | A realistic interruption, ambiguity or wrong result handled visibly |
| Proof | A fair comparison or invariant, an inspectable receipt and a way to repeat the check |

Reset the fixture and rehearse from a clean account. Check links with judge-level access. Label prerecorded, accelerated, simulated and cached steps. Compare the video, live build, README, benchmark, submission text and actual revision. Remove overstated guarantees and confirm required attribution, deadlines and upload status.

## Worked review

### Can the crew dismantle the set?

**Illustration only.** An editor needs two usable angles of a letter changing hands. A fictional search tool locates likely timestamps. The editor confirms each usable angle. The alternative is ordinary search plus the camera log. A false declaration of coverage could cost a reshoot.

Before testing, define the unit as **one distinct usable angle at the handoff**. A duplicate export adds no coverage. An obscured hand needs review. The editor must confirm the result. Compare time to a correct decision on matched, unseen scenes, including review time. Agree on the minimum useful saving with the crew before the trial.

| Staged input | Expected decision | Hypothetical observation |
|---|---|---|
| One clear angle and two exports of it | One confirmed angle, request another | Tool counts three clips as three angles |
| Another camera with the hand hidden | Review needed, keep the count at one | Tool asks for review |
| A clear second angle | Two only after the editor confirms both | Editor confirms two and can reopen both moments |

**Verdict — hold the coverage claim.** The first case can send the crew home too soon. The second and third cases show useful behaviour worth preserving. Speed cannot compensate for this failure.

**Smallest fix.** Count confirmed angles per action using reliable source identity. Send uncertain matches to review. Preserve timestamp search and the editor's final say. Avoid adding a timeline editor.

**Retest.** Repeat all three cases, then add a cropped re-export with missing camera metadata. Require zero false clearances in these cases. If that passes, compare time and correction effort on new scenes. If a camera log already performs as well, keep the simpler approach. Passing these few cases would still leave general reliability unmeasured.

## Report

```text
Verdict       Decision for this audience and environment, plus what would reverse it
Scope         Build, baseline, checks run and important limits
Strongest     One result worth keeping and the evidence behind it
Weakest       Most consequential failure or unknown, with reproduction steps
Comparison    Same task, actual outcomes, trade-offs and relevant evidence levels
Next moves    Up to three fixes or tests, each with acceptance criteria and risk
Preserve      What already works and what to leave out
Retest        Changed results, remaining blockers and final decision
```

For a narrow review, lead with the failing step, its consequence and the check that would close it. For a competition, add the rubric map and the strongest moment to demonstrate. If nothing material is wrong, explain the evidence for that conclusion and the limits of the review.
