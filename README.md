# Goat Cookbook

**Three reusable guides for choosing, building and evaluating software** · Edition 2 · 23 December 2026

Start with the decision in front of you. Each guide works independently. If the idea is settled, start with Foundation. If the product already works and you want an honest assessment, start with Benchmark.

| I need to… | Open | What I should get back |
|---|---|---|
| Find an original idea or challenge one | [Goated Research](./goated_research.md) | A decision, the strongest alternative and the first test that could change the decision |
| Start a repo, fix a bug or continue a build | [Goated Foundation](./goated_foundation.md) | A working change, evidence of success and failure handling, and a clear handoff |
| Know whether a change helped or a product is ready | [Goated Benchmark](./goated_benchmark.md) | A verdict, evidence, blockers and the few improvements worth making |

## Use it in a project

Give your coding assistant access to the relevant file or attach it to the request. Include the repo, brief or example that matters. In a new session, point to the current project state. For repeated use, put the relevant prompt and a link or local path in your existing project instructions.

### My everyday build prompt

> Use Goated Foundation for this change. If the goal is unclear, use Goated Research to resolve only the open question. Build the smallest complete version, then use Goated Benchmark to challenge the main claim. Fix any regression you introduce and verify it again. Show me what works, what could still break and the next decision. Skip any step that adds no useful evidence.

### Find the right thing to build

> Read Goated Research and investigate this brief with fresh sources. Show me a real moment where the current approach breaks down. Compare genuinely different directions, challenge the strongest one and recommend a build, a first test, a narrower scope or a pass. Respect the time and access we actually have.

### Build or continue

> Read Goated Foundation and inspect this repo. Continue the agreed work from the last verified state. Preserve existing changes. Implement the smallest complete path, test the important failure, check the real integration where required and leave evidence someone else can reproduce.

### Fix a bug without expanding the job

> Use Goated Foundation for this defect. Reproduce it, fix the cause, rerun the same case and check the nearest behaviour that could regress. Keep the diff focused. Tell me what passed and what you could not verify.

### Review a build

> Use Goated Benchmark in review-only mode. Compare this revision with the best existing way to do the job. Check the main claim, the hardest realistic failure and the evidence behind both. Give me a verdict, what to preserve and up to three changes worth making.

### Improve a build and verify the result

> Use Goated Benchmark to identify the most consequential gap. Use Goated Foundation to fix it within scope. Repeat the original comparison and check for regressions. Show what changed, what remains uncertain and whether the verdict changed.

## Pass work between guides

Carry forward only what the next decision needs. Use the existing issue, review or project notes.

| Handoff | Take with you |
|---|---|
| Research → Foundation | User, trigger, input, proposed mechanism, strongest substitute, first test, stop condition and constraints |
| Foundation → Benchmark | Revision, environment, acceptance criteria, reproduction steps, important failure, evidence and known gaps |
| Benchmark → Foundation | The failing case or decisive unknown, smallest useful change, what to preserve and how to retest |
| Benchmark → Research | The observation that invalidated the premise and what evidence would justify reopening it |

**Follow one example end to end.** A film crew is about to dismantle a set. Can the editor prove they have two usable angles of a handoff? See how to [test the idea](./goated_research.md#a-worked-transfer-outside-finance), [build the first workflow](./goated_foundation.md#a-first-build-with-an-uncertain-dependency) and [spot a convincing but wrong result](./goated_benchmark.md#can-the-crew-dismantle-the-set).

## Keep it useful

- Match the process to the stakes. A copy fix needs a focused check. A change that can move money or lose data needs proof of recovery.
- Keep project facts in the project. Recheck current versions, service behaviour, rules and access when a decision depends on them. The edition date records when these guides changed.
- For repeatable team use, pin the guide revision with the project. When adopting a newer version, review the differences against the project's instructions.
- When a failure teaches a durable lesson, turn it into a regression check. Update the guide only if the lesson changes a decision across projects. Replace overlapping advice and keep the shortest useful example.
