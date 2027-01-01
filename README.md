# Goat Cookbook

**Five reusable guides for choosing, building, evaluating, presenting and recording software** · Updated 1 January 2027

Start with the decision in front of you. Each guide works independently. If the idea is settled, start with Foundation. If the product already works and you want an honest assessment, start with Benchmark. When you have a result worth showing, use Presentation. When it's time to record it, use Demo.

| I need to… | Open | What I should get back |
|---|---|---|
| Find an original idea or challenge one | [Goated Research](./goated_research.md) | A decision, the strongest alternative, what depends on the sponsor and the first test |
| Start a repo, fix a bug or continue a build | [Goated Foundation](./goated_foundation.md) | A working change, evidence of success and failure handling, and a clear handoff |
| Know whether a change helped or a product is ready | [Goated Benchmark](./goated_benchmark.md) | A verdict, evidence, blockers and the few improvements worth making |
| Plan a product demo or write a launch post | [Goated Presentation](./goated-presentation/SKILL.md) | A story built around one visible result, with timed shots, narration and launch copy as needed |
| Record the demo and turn it into a video | [Goated Demo](./goated-demo/SKILL.md) | A script you approve, a recorded walkthrough with voiceover and one MP4 |

## Use it in a project

Give your coding assistant access to the relevant file or attach it to the request. Include the repo, brief or example that matters. In a new session, point to the current project state. For repeated use, put the relevant prompt and a link or local path in your existing project instructions.

### My everyday build prompt

> Use Goated Foundation for this change. If the goal is unclear, use Goated Research to resolve only the open question. Build the smallest complete version, then use Goated Benchmark to challenge the main claim. Fix any regression you introduce and verify it again. Show me what works, what could still break and the next decision. Skip any step that adds no useful evidence.

### Find the right thing to build

> Use Goated Research on this brief. Challenge the strongest claim, show what breaks without the sponsor and give me a decisive test. Pick one harder technical task I can learn to own.

### Build or continue

> Read Goated Foundation and inspect this repo. Continue the agreed work from the last verified state. Preserve existing changes. Implement the smallest complete path, test the important failure, check the real integration where required and leave evidence someone else can reproduce.

### Fix a bug without expanding the job

> Use Goated Foundation for this defect. Reproduce it, fix the cause, rerun the same case and check the nearest behaviour that could regress. Keep the diff focused. Tell me what passed and what you could not verify.

### Review a build

> Use Goated Benchmark in review-only mode. Compare this revision with the best existing way to do the job. Check the main claim, the hardest realistic failure and the evidence behind both. Give me a verdict, what to preserve and up to three changes worth making.

### Improve a build and verify the result

> Use Goated Benchmark to identify the most consequential gap. Use Goated Foundation to fix it within scope. Repeat the original comparison and check for regressions. Show what changed, what remains uncertain and whether the verdict changed.

### Present a product

[Goated Presentation](./goated-presentation/SKILL.md) works as a single file. Attach it to a chat with your clips, brief or project. For Claude Code, copy the `goated-presentation` folder into your project's `.claude/skills/` directory, then use `/goated-presentation` with your request.

> Use Goated Presentation on this project. Pick the most surprising thing a judge can verify. Turn it into a two-minute demo with exact voiceover, screen actions, CapCut edit cues and a recording checklist. Give me a 25-second cut for people scrolling on mute and one matching X post. Keep any staging or testnet use clear. Flag shots I still need to record.

For a smaller job, ask for the one thing you need.

> Use Goated Presentation. Write one X post in my voice for this clip. Give people a reason to press play, include one detail they can check and keep it under 240 characters. Return just the post.

### Record the demo

[Goated Demo](./goated-demo/SKILL.md) also works as a single file. For Claude Code, copy the `goated-demo` folder into your project's `.claude/skills/` directory, then use `/goated-demo`.

> Use Goated Demo on this app. The demo is for [hackathon], the limit is [length], and the rules are at [link]. Write the script first and stop so I can read it. Once I say yes, make the voice, record the scenes, tell me which clips I need to record myself, and join everything into one MP4.

## Pass work between guides

Carry forward only what the next decision needs. Use the existing issue, review or project notes.

| Handoff | Take with you |
|---|---|
| Research → Foundation | User, input, essential capability, original work, strongest substitute, first test, stop condition and one skill to practise |
| Foundation → Benchmark | Revision, environment, acceptance criteria, reproduction steps, important failure, evidence and known gaps |
| Benchmark → Foundation | The failing case or decisive unknown, smallest useful change, what to preserve and how to retest |
| Benchmark → Presentation | The verified change, one difficult case, what was simulated, the exact capture to use and any limits on the claim |
| Presentation → Demo | The approved words, the screen action for each scene, the time limit and the clips only you can record |
| Benchmark → Research | The observation that invalidated the premise and what evidence would justify reopening it |

**Carry one decision across the guides.** [Check the central claim](./goated_research.md#5-run-the-smallest-decisive-test), [build the first workflow](./goated_foundation.md#a-first-build-with-an-uncertain-dependency), [test the result](./goated_benchmark.md#test-the-claim) and [show the change](./goated-presentation/SKILL.md#3-build-the-cut-around-the-proof) using the same input.

## Keep it useful

- Match the process to the stakes. A copy fix needs a focused check. A change that can move money or lose data needs proof of recovery.
- Keep project facts in the project. Recheck current versions, service behaviour, rules and access when a decision depends on them. The edition date records when these guides changed.
- For repeatable team use, pin the guide revision with the project. When adopting a newer version, review the differences against the project's instructions.
- When a failure teaches a durable lesson, turn it into a regression check. Update the guide only if the lesson changes a decision across projects. Replace overlapping advice and keep the shortest useful example.
