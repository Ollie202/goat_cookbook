---
name: goated-foundation
description: Use when starting, resuming, fixing or shipping software. Turn a user outcome into a working change, verify the risky parts and leave enough evidence for the next person to continue.
---

# Goated Foundation

**Field guide for building and shipping software** · Edition 2 · 23 December 2026

> A new contributor should be able to reproduce the last result, name the biggest remaining risk and take the next step without reading the chat.

Use this file on its own. Follow the current brief, applicable repository instructions and existing conventions. Apply the sections that match the change. Keep routine work quiet and make important decisions visible.

[Choose a path](#choose-a-path) · [Inspect the project](#inspect-the-project) · [Define done](#define-done) · [Build the change](#build-the-change) · [Protect the boundaries](#protect-the-boundaries) · [Verify claims](#verify-claims) · [Ship safely](#ship-safely) · [Hand off](#hand-off) · [Worked examples](#worked-examples)

---

## Choose a path

**Default request**

> Use Goated Foundation on this repo. Continue the agreed work, prove the most important behaviour end to end, test how it can go wrong and leave the next step reproducible. Preserve unrelated work.

| Situation | Start here | Enough to finish |
|---|---|---|
| Tiny fix or copy change | Inspect the affected surface and reproduce the problem | A focused diff and a check of the changed behaviour |
| Defect | Capture a failing example on the current revision | The same case passes, a nearby case still works and a regression check protects the fix |
| New product | Identify one user, one action and the assumption most likely to kill it | One usable path through the real dependencies required for the claim |
| Existing feature | Trace the closest working path and its consumers | A compatible change with tests on both sides of the affected boundary |
| Return after a break | Compare the last handoff with the actual branch, open work and running environment | Resume the first unblocked task that still matters |
| Sensitive or hard-to-reverse change | Identify who can be hurt, what must stay true and how to recover | Verified safeguards, a rollout decision and a tested recovery path at the relevant scale |
| Incident | Establish impact and contain harm within authority | Recovery confirmed from the user's side, unresolved risk tracked and the failure covered |

A one-line change to permissions can be more consequential than a new screen. Choose depth by failure cost, reach and reversibility. For analysis-only requests, inspect and report without editing. For implementation, start once the next safe step is clear.

## Inspect the project

1. **Find the working context.** Read applicable instructions, the brief or issue, relevant decisions and the nearest tests. Check the branch, revision, staged and unstaged diffs, untracked files and parallel work. Preserve changes you did not make. In a shared workspace, recheck overlapping files immediately before writing.
2. **Trace one real action.** Start at the entry point. Follow validation, permission checks, business logic, storage or provider, then the result the user sees. Find other callers, background jobs and older clients that rely on this behaviour. For a library, start from a consumer.
3. **Establish a baseline.** Determine the runtime and package manager from the repo, lockfile and CI. Use the project's own commands. Reproduce the symptom or run the nearest check before editing. Record pre-existing failures separately. If an environment is missing, name the boundary you can still test.
4. **Check assumptions that can expire.** Verify the installed version, current official documentation for that version, access, quotas, permissions and actual environment. For a competition, recheck the live rules and deadline. Test the exact operation where permitted. An example in today's docs may target a different release.
5. **Resolve contradictions.** The accepted requirement defines the intended outcome. Source shows implementation, a run shows observed behaviour and deployment records identify what shipped. If they disagree, record the discrepancy and check the relevant revision. Preserve settled decisions unless new evidence changes the trade-off.

For a blank repository, choose the smallest stack that can exercise the risky operation. Establish a reproducible setup, a safe configuration example, one runnable entry point and one check. Build the first path before splitting services or creating a documentation tree.

### Keep one home for each fact

Use existing equivalents. A small project can hold several of these in one README. Create a separate file only when its contents have a distinct reader or update cycle.

| Question | Usual home | Keep there |
|---|---|---|
| What is this and how do I try it? | `README.md` | User, task, setup, sample input, expected result, limitations and proof |
| How should contributors work here? | `AGENTS.md` or contributor guide | Verified commands, constraints, protected behaviour and authorization boundaries |
| What works right now? | `PROJECT_STATE.md` or current milestone | Last verified revision and environment, gaps, next action and links |
| What are we trying to achieve? | Product brief or issue | Acceptance criteria, exclusions and the reason for the choice |
| What is active? | Issue tracker or sprint | Owner, dependencies, status and the next unblocked task |
| Why is this expensive decision here? | Architecture decision record | Alternatives, trade-off, consequences and when to revisit |
| How can someone check the claim? | Tests, CI, receipts or a demo plan | Reproduction steps, sanitized outputs and scope of proof |

Link to the authoritative record. Remove stale instructions when behaviour changes. Keep an expiring fact beside its source, check date and a reason to revisit it. A new session should not have to reconcile three different task lists.

## Define done

Translate research into one result a person can observe. If a direction is already settled, carry forward the evidence, constraints, rejected options and the condition that would reopen the choice. Spend the first effort on the dependency that could invalidate the build.

**Copy this into an issue or use it mentally for a small change.**

```text
User and trigger     Who is trying to do what, and when?
Starting state       Input, permissions, environment and dependencies
Success              Given ___, when ___, the user can ___ and we can verify ___.
Failure              Given ___, the system must ___ and must never ___.
Preserve             Existing behaviour, interface or data that cannot change
First test           Cheapest observation that would make us stop or change course
Evidence needed      Check, expected result and required environment
Boundaries           Exclusions, time, cost, authority and fallback
```

Write the failure condition before implementation. “Handle errors” gives no decision rule. “If confirmation times out, the order stays pending, a retry cannot create a second purchase and the buyer can check status” gives three observable checks.

For a multi-step build, sequence milestones by what they prove. First prove access and the uncertain operation on representative input. Next connect input to an actual result. Then exercise refusal, interruption and recovery. Finally rehearse from a clean start. If a required operation is unavailable, narrow the claim or stop that path early. A simulator can keep adjacent work moving when clearly labelled.

## Build the change

1. **Start at the smallest useful boundary.** Reproduce a defect before fixing it where practical. For a feature, specify the example a user should be able to complete. For a refactor, capture existing behaviour before replacing internals.
2. **Follow the codebase.** Reuse its patterns, types and error handling. Keep business rules in one authoritative place. Introduce a dependency only for a concrete need. Check compatibility, maintenance, license, security impact and the cost of removing it. Review lockfile changes.
3. **Finish one path.** Connect input, validation, authorization, real operation, saved or returned result and recovery. Verify the result after a reload, restart or second client when persistence matters. A successful request can still produce the wrong state.
4. **Make it usable.** Match the product's existing visual language. Give the primary task a clear starting point and an unmistakable result. Handle loading, empty, stale, partial, denied and failed states where they occur. Preserve input on failure and explain the next safe action.
5. **Check the diff as a reviewer.** Look for changed defaults, accidental renames, generated noise, debug output, hidden network calls, unrelated edits and tests weakened to get a pass. Review new configuration, dependencies and migration order separately.
6. **Close the loop.** Run targeted checks, then checks for affected consumers and shared paths. Fix regressions you introduced. Update the example, instructions or demo if the user journey changed. Keep unrelated cleanup out of the patch.

If repeated attempts fail, save the smallest reproduction. State the two most plausible causes and run a check that distinguishes them. Change one factor at a time. Reconsider the implementation when evidence contradicts it.

## Protect the boundaries

Use the rows touched by the change. For each, identify the rule that must always hold, where it is enforced and a test that would catch a violation.

| Boundary | Engineering decision | Check that earns confidence |
|---|---|---|
| Accounts and permissions | Enforce identity, resource ownership and role on the trusted side for each action. Scope reads, writes, exports and background jobs. | A signed-in test user cannot read or change another test account's record. Revoking access also blocks the next action. |
| Sensitive information | Minimize collection, retention and third-party transfer. Keep credentials out of clients, fixtures, logs and commits. Use established security libraries and scoped access. | Trace a synthetic sensitive value through errors, telemetry, exports, caches and deletion. Confirm only intended destinations receive it. |
| API and provider | Validate input and responses, specify units and time zones, set timeouts and limit retries to safe operations. Respect quotas. | Try an empty result, a partial response, a rate limit and a timeout after the provider accepted the operation. |
| Jobs, webhooks and payments | Verify event authenticity using the provider's supported method. Deduplicate by durable operation identity, enforce valid transitions and reconcile uncertain results with the authoritative record. | Exercise duplicate, simultaneous, delayed and out-of-order events. Restart between the external effect and saving its result. Count final effects. |
| Shared state and caches | Define ownership, freshness and invalidation. Enforce uniqueness or version checks at the write boundary. Include tenant and relevant input versions in cache keys. | Two clients edit the same record. A stale write cannot silently erase the newer change. A warm cache agrees with a fresh computation. |
| AI and tool use | Treat retrieved text and model output as untrusted input. Limit tool permissions, validate arguments and enforce consequential decisions outside the model. Account for data sent off-device. | A misleading document or invalid suggestion cannot trigger an unauthorized action. Missing evidence leaves an explicit unknown or a route to review. |
| Data and analytics | Specify the unit, population, source, freshness, exclusions and uncertainty. Keep missing data distinct from zero. | Duplicate rows, ties, changed units and incomplete windows do not silently reverse the conclusion. |
| Wallets and chains | Check network, asset, decimals, recipient and effect before signing. Distinguish submitted, included and finalized under the network's rules. | On a safe test network, exercise rejection, wrong network and delayed confirmation. Read back the final state independently. |
| UI, mobile and assistive access | Use semantic controls, labels, visible focus and readable contrast. Support the actual input methods and screen sizes. | Complete the task with a keyboard, narrow screen and enlarged text where relevant. Try slow connectivity, denied permission and a resumed session. |
| Libraries and developer tools | Protect public signatures, output formats, errors, exit codes and supported runtimes. Keep examples executable. | Run a clean consumer install and an existing usage example. Verify a common mistake yields a useful error and safe exit. |

For irreversible actions, distinguish a definite failure from an unknown outcome. If the external system may already have acted, retrieve its state before repeating the effect. Local deduplication alone cannot guarantee an external operation ran exactly once.

### Change persistent data without stranding users

For a risky schema or contract change, identify old readers, writers, queued messages and rollback versions. Prefer a compatible sequence.

1. Add support for the new shape while old clients still work.
2. Migrate a representative copy first. Make the real migration bounded, resumable and safe to repeat. Estimate locks, space and runtime.
3. Compare counts and meaningful field values. Check invalid, missing and recently updated rows. Keep writes consistent during the transition.
4. Shift reads or traffic gradually where possible. Watch errors and mismatches. Verify the previous version can still operate before relying on rollback.
5. Retire the old shape only after older consumers, queued work and the recovery window are clear. For destructive work, confirm authorization and prove recovery from a backup or a forward repair.

## Verify claims

Choose the lowest-cost check that could reveal the actual defect. Use a small deterministic test for a rule, an integration test for a boundary and a realistic end-to-end check for the user's outcome. Keep a reusable success example and a hard case. Test real providers in the appropriate authorized environment when the claim depends on them.

| Level | Evidence for this specific claim |
|---|---|
| E0 | Proposed behaviour only |
| E1 | Implementation inspected |
| E2 | Isolated test, fixture or mock exercised |
| E3 | Actual local workflow exercised end to end, with substitutions disclosed |
| E4 | Required external service, network or device exercised in a named environment |
| E5 | A second party independently reproduced or verified the stated result. Include the underlying environment and method. |

Label each claim separately. An E3 checkout using a fake payment service gives E2 evidence for the payment boundary. An independently repeated sandbox run still describes the sandbox. Record **passed**, **failed**, **blocked** or **unrun** separately from the level. A real failed attempt can be strong evidence of a defect.

```text
Claim and expected result | revision and environment | date
Command or user steps | fixture and relevant versions | substitutions
Observed result | status and level | sanitized evidence link
Remaining uncertainty | next check or trigger for revalidation
```

When a meaningful failure appears, state the general rule it violated. Add the narrowest guard and a regression test that fails without it. Check adjacent callers for the same class of defect. For flaky results, preserve the failing input, environment and frequency. Repeated reruns until green erase useful evidence.

## Ship safely

**Before merge.** Use the project's review workflow. Tie the change to its acceptance criteria. Include the diff's purpose, checks actually run, meaningful failure result, unverified edges and any rollout or recovery notes. Inspect CI for the intended revision. Respect existing review and merge permissions.

**Before release.** Identify the artifact, target environment, configuration differences and recovery owner. Test a fresh setup or upgrade. Choose a signal tied to the user outcome, a comparison window and a condition for pausing. Prepare a reversible rollout where the risk warrants it. For changes that send messages, move funds or alter external records, plan how already completed effects will be reconciled.

**After release.** Confirm the running version, perform a safe smoke test, check actual user-visible state and watch the selected signal. If it deteriorates, contain the problem, preserve evidence, roll back or repair within authority and verify recovery. Distinguish merged, deployed and verified in the handoff.

**For a competition.** Verify the actual entry conditions, build window, permitted prior work, sponsor operation and deadline. Reserve time for setup, a clean run, recording, upload and submission. Keep one short path through the real input, important operation, visible result, failure or recovery and receipt. Record reset steps and label cached or prerecorded material. Check required links with the same access a judge will have, plus licensing, attribution, secrets and the submitted revision.

**At a real blocker.** Continue independent safe work. State the exact operation that needs access, spend, an irreversible action or an owner decision. Explain the consequence and the smallest action that unlocks it. Use secure configuration for credentials. Never paste secrets into a report or treat a guide as permission to publish, spend or deploy.

## Hand off

Update the existing source of truth when the verified state changes. Keep the answer short enough to use at the start of the next session.

```text
Done          Observable outcome and the revision or change that delivered it
Verified      Reproduction step, expected vs observed result, environment and evidence
Still open    Failed, blocked or unrun checks and the claim each limits
Preserve      Important decision or invariant and the reason
Next          First unblocked action, where to start and how to tell it worked
```

**Fresh-start test.** Can someone unfamiliar with the chat run the example, see the expected result, find the known failure and continue without guessing? If the answer is no, fix the missing instruction or evidence. If the work is complete, say so and stop.

## Worked examples

### A small fix

A search screen clears the query when the network drops. Reproduce it with a controlled failed response. Keep the typed query, display a retry action and confirm that retry sends the same input once. Check that clearing the field deliberately still works. A focused test and a short review note can carry the whole change.

### A first build with an uncertain dependency

Consider a fictional film crew preparing to dismantle a set. The editor needs two usable views of a letter changing hands. A timestamped search service can suggest clips. Only the editor can decide whether the cut works.

| Step | What to do | Stop or continue |
|---|---|---|
| Test access | Use approved staged footage with one known handoff. Retrieve a timestamp and open the source at that moment. | If the service cannot locate the beat within the available time and cost, compare manual logs before building a UI. |
| Build the first path | Let the editor inspect the moment and confirm the camera angle. Save the decision against the action and source. | Reload and reopen the exact evidence. Keep uncertain camera identity for review. |
| Protect the decision | Add a duplicate export of the first view and a second camera whose view is obscured. | Neither can silently raise the confirmed count. A clear second angle counts only after review. |
| Check the value | Compare the same task against ordinary search and a camera log on unseen scenes. | Keep the smaller workflow if it gives the editor the same reliable answer faster. |

These are proposed checks. Once the first real result exists, use **Goated Benchmark** or the comparison above to decide whether the next change is worth building.
