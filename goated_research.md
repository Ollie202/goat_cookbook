---
name: goated-research
description: Use for hackathon research, product discovery, winner analysis and idea validation. Start with fresh evidence, explore different problems, challenge the strongest alternatives and recommend a build, a decisive experiment or a pass.
---

# Goated Research

**Field guide for choosing what to build** · Edition 2 · 23 December 2026

> Give a builder a reason to care, a reason to believe, and something useful to try today.

Use this as a standalone brief. A link, screenshot, technology, problem or half-formed idea is enough to start. Read the guide once per research assignment. Apply the relevant sections quietly. Give the reader the discoveries and the decision in plain English.

[Start a run](#start-a-run) · [Find evidence](#find-evidence) · [Create alternatives](#create-alternatives) · [Challenge the shortlist](#challenge-the-shortlist) · [Design the proof](#design-the-proof) · [Decide](#decide) · [Deliver](#deliver) · [Study the cases](#study-the-cases) · [Check the work](#check-the-work)

---

## Start a run

**Default request**

> Run Goated Research on [link or brief]. Find the most interesting opportunity we can credibly demonstrate in time. Show the strongest alternative, the evidence that changed your mind and the first experiment. If the field is weak, say so.

When the user says **“Use Goated Research on this,”** apply the same process. In a fresh workspace, attach the file or include its contents with the brief. The guide requires no companion file, private history or specific tool.

| Request | Start with | Finish with |
|---|---|---|
| Find something to build | Current rules, sponsor capabilities and independent accounts of real situations | A varied shortlist and one decision |
| Give me ten ideas | Explore widely and remove disguised duplicates | Up to ten concise directions, with the strongest few developed |
| Challenge my idea | Find the strongest existing substitute and the most damaging counterexample | Keep, narrow, pivot or drop, with evidence |
| Walk me through the winners | Confirm roster, ranks, tracks and prize types | Cover every requested entry, including gaps in verification |
| Compare events | Check eligibility, time, accessible rewards and work required | Best use of the builder's limited time, including the option to pass |
| Explore a product outside an event | User success, access, adoption and economics | A demand test and a technical test |

Carry forward known constraints. Check time zone, actual focused hours, budget, team, skills, location, hardware, accounts, prior work and previously rejected directions. Ask only when a missing answer changes the decision. State reasonable assumptions and continue. Keep private material out of public searches.

### What the builder should see first

For an open brief, make the first screen useful even if the reader stops there. Put the recommendation in natural language. Use the rest of the answer to support it.

> **[Build / Test first / Narrow / Pass] — [the user and the outcome].**  
> [One moment the reader can picture.] [One sourced detail that makes the opportunity interesting.]  
> **Why this might fail** — [the strongest objection or existing solution].  
> **First move** — [the smallest test, its time limit and the result that would change the decision].

### A time limit for indecision

Use this three-hour sprint as a **planning budget** for an open brief. Scale it to the time available. Never imply you spent time or performed work you did not.

| Budget | Work | Leave with |
|---|---|---|
| 30 min | Verify event, access and sponsor capabilities | A reason to enter and the first constraint that could stop us |
| 45 min | Find real situations, current alternatives and past entrants | Three concrete scenes and one surprising contradiction |
| 30 min | Combine different fields, test assumptions and remove duplicates | A small set of genuinely different mechanisms |
| 45 min | Check the closest competitors and try the hardest dependency | Evidence for or against each finalist |
| 30 min | Choose, script and scope | One decision, the next action and a fallback |

Within the first ten minutes, look for a question, an overlooked input and a cheap way to learn something. Keep them provisional. Protect time for testing, recording and submission. If more searching would not change the next action, stop searching.

## Find evidence

### Check what changed

Start each new hackathon investigation with live research. Reuse earlier findings as leads. Recheck current rules, deadlines, releases, examples, recent entries, winners, public repositories, relevant papers and competing products. Prioritize the last 30–90 days, then the last year. Use older primary sources when they still define a process or establish prior art. Explain their relevance.

If live access is unavailable, say what could not be checked. Work from supplied evidence, mark proposals provisional and identify the precise verification needed. Never invent a source, an interview, a test result, a demo view or an empty competitive landscape.

For decision-changing claims, keep a compact record with the claim, dated link, exact supporting detail, scope and consequence. Separate **fact**, **inference**, **unknown** and **blocker**. Report conflicting evidence beside the claim. A copied press release counts as one account, however many sites repeat it.

### Establish the competition

Check official terms, amendments and the actual submission page. Resolve discrepancies or give the stricter feasible plan and flag the uncertainty.

- **Entry.** Confirm geography, identity checks, age, solo or team rules, project reuse, permitted build dates, track overlap and disqualifiers.
- **Clock.** Record opening and closing times with zones, convert to local time, count usable work sessions, and reserve time for a clean installation and upload.
- **Rewards.** Split money, tokens, hardware, credits and subscriptions. Count cash-paying places separately from total placements. Check restrictions on payout or delivery. Never infer personal odds from total submissions.
- **Judging.** Record the published rubric, track-specific question, mandatory technology, repository visibility, attribution, licensing, demo length, hosting and submission method. Keep any inferred sponsor priorities separate.
- **Access.** Check geography, KYC, free tiers, credits, device support, approval queues, permissions and whether a judge can actually try the critical action.

Complete the sentence **“A convincing entry in this track would let a judge verify ___ by doing ___.”** Map each important criterion to one observable result. If an essential requirement is impossible, recommend a viable track change or pass early.

### Read the technology closely

Inspect current schemas, examples, SDK interfaces, sample responses, changelogs and limitations. Select three to five useful capabilities when available. Record each in one line.

```text
Exact operation → input and output → unusual fact or guarantee
→ what it still cannot establish → user decision it could change → smallest real check
```

Look at units, time resolution, identifiers, permissions, missing fields, rate limits, costs, freshness and where execution happens. For each promising capability, find a failure a novice would miss. Can one real event produce three rows? Can an apparent zero mean the service failed? Does a device permit the action in the background?

**Remove the sponsor mentally.** Specify the result the user loses, or the work, cost or delay that returns. Try the strongest substitute. If a free alternative gives the same outcome under the same constraints, explain why this integration still serves the brief or downgrade it. Never claim exclusivity without evidence. Compare against the official starter example.

### Study the field without copying it

For discovery, sample roughly three to ten comparable builds when evidence permits. Start with the same track and prior editions. Extend to similar technologies, users and build windows. Include a credible non-winner, ordinary product or official starter as a control. Winner-only comparisons hide features everyone had.

For a full teardown, verify the complete roster first. Keep honourable mentions separate. For each project, explain the person, the problem, what changes on screen, how the sponsor contributes, the hardest implementation choice, proof, limitation and transferable lesson. Tie **likely reasons** to the rubric. Only attribute a judging rationale to judges who stated it.

Use precise evidence labels. Different labels answer different questions.

| Evidence | What it supports | What remains open |
|---|---|---|
| Organizer result | Placement and published criteria | Why judges chose it |
| Team statement or README | Claimed design, counts and results | Whether the implementation matches |
| Demo watched | What happened on screen, with timestamp when useful | Hidden setup, live data and reliability |
| Source inspected | Commit, file and actual logic | Whether the deployed service ran that revision |
| Record checked | The specific transaction, output or evaluation observed | Other runs and real-world impact |
| Reproduced | Inputs, environment, steps and observed result | Performance beyond the tested cases |

When code is public, trace one central path from input through transformation, exceptions and integration to output. Inspect the corresponding test or failure branch. Prefer a dated commit within the build window. Mark later changes and unavailable evidence. Distinguish mainnet, testnet, simulation, replay, fixture and mock. A repository link alone establishes none of these.

### Find three scenes before naming products

Run a separate search outside the sponsor's community. Read support threads, practitioner discussions, rejected forms, issue trackers, manuals, datasets and descriptions of workarounds. Search the phrases people use when something goes wrong. Also study what people do for pleasure, expression, pride, accessibility or belonging.

| Where to look | Search in the user's vocabulary |
|---|---|
| Missing evidence | “wish I had taken”, “how do I prove”, “lost the original” |
| Repeated work | “re-enter every”, “copy into a spreadsheet”, “sent it back again” |
| Two records disagree | “shows paid but”, “count doesn't match”, “still pending after” |
| Expiring opportunity | “before we pack up”, “too late to change”, “only found out after” |
| Creative workarounds | “made this for my friends”, “my own template”, “wish we could replay” |

Write three short scenes using **person → moment → object in hand → current workaround → consequence**. Label reported incidents, reconstructed examples and fictional illustrations separately. A forum post can establish that something happened. Find independent support before claiming it happens frequently. Look for a case where the existing solution works well.

Walk each scene backward and forward. What disappears? What survives accidentally? Who has to repeat someone else's work? Who learns too late? Would this still help if the user had done nothing to prepare? Where would a phone call, a spreadsheet, a search or a general AI tool already be enough?

## Create alternatives

**Generate before scoring.** For broad discovery, explore roughly 20–30 short possibilities when the evidence supports it. Treat that as a search budget. A short, varied set is better than a quota filled with variations. Leave names, slogans and feature lists until the mechanism is clear.

### Work from both directions

Start with a scene and find what could change it. Separately, start with a technical capability and look for a profession or activity that would value its exact output. Keep the intersections where a specific input supports an unexpected, useful action.

| Creative move | Question to investigate | Proof to look for |
|---|---|---|
| Recover evidence | What useful detail survives in material created for another reason? | A recoverable detail with a link to the original |
| Change the moment | When does a cheap correction become an expensive repair? | The last point when a user can still intervene |
| Reconstruct the whole | Where do several records describe one event, or one record hide several? | A reconciled result that differs from the raw count |
| Find a mismatch | Which systems disagree on time, units, ownership or finality? | The same case interpreted correctly under both sets of rules |
| Measure the hidden cost | What disappears between the displayed promise and actual delivery? | An itemized difference someone can verify |
| Borrow expert practice | What does a specialist check that other people cannot easily check? | A rule, comparison or exception the specialist recognizes |
| Reverse the usual task | Everyone helps people start. Who helps them stop, recover, repair or hand over? | A completed neglected step |
| Change the input | Could a person point, listen, photograph, gesture or bring an existing object? | A removed step, new accessibility or different experience |
| Make something worth sharing | What would people enjoy creating together, keeping or revisiting? | A specific person who would share it and why |
| Localize the workflow | What changes under a local form, language, habit, connection failure or device limit? | A local requirement the standard flow fails |

Try one promising route without AI, one without a dashboard and one outside the sponsor's usual market. For a narrow technical track, vary the underlying operations and users within its rules.

**Transfer two lessons.** Strip the names from two unrelated builds. Write each lesson as a verb and an object. Combine one way of finding the problem with one way of handling ambiguity or delivering the result. Change the person, stakes and source material. Remove any ingredient that adds no value. Check whether the combination already exists.

### Keep room for delight

Give a creative or social brief the same care as a costly operational problem. Look for what someone already collects, edits, improvises or sends to another person. Ask who would want the result even if it carried no rewards. Compare with the playful workaround people already enjoy. Saving time can make a creative experience worse if the time spent together was the point.

For example, imagine a choir where every singer records a different harmony at home. A pitch about automatic mixing might miss the moment each singer wants to hear how their own part changes the whole. Try one rehearsal where singers can bring their part in and out of a shared recording. Compare it with the conductor's normal practice tracks. Watch whether singers voluntarily replay a difficult phrase and can rejoin the group correctly. If the ordinary tracks do the same job, retire the idea. This is a fictional experiment awaiting evidence, consent and a prior-art check.

### Stop disguised repetition

Give each candidate a short description in the same order.

```text
Who acts | trigger | existing input | decisive operation | changed action | evidence left behind
```

Cover the brand, industry, chain and interface. If two candidates still perform the same operation and lead to the same action for the same underlying problem, merge them. A dashboard, bot and browser extension for the same alert count as one direction unless the delivery method removes a real obstacle.

Default away from generic agent spending controls, transaction firewalls, trading assistants, portfolio trackers, signal bots, payment wrappers, chatbots, clones and single-call AI summaries. Reopen a category when the brief requires it or a documented failure gives it a materially different outcome. A familiar interface can be excellent when the work behind it matters.

After a rejection, record the reason in ordinary language. On the next pass, change the source of evidence or the job itself. If all survivors are alike, leave the current community and inspect a different profession, moment or type of input. Reopen a rejected direction only when you can name the new fact that changes the verdict.

## Challenge the shortlist

Take the best two or three through the same checks. Keep one unconventional candidate long enough to test its hardest assumption. Early uncertainty is a reason to find a cheap experiment.

### Give the incumbent every advantage

Search the job, mechanism, old terminology and adjacent industries across products, documentation, open-source projects, research and recent hackathon submissions. Include support staff, ordinary tools and doing nothing. Check the latest version of the closest alternative, including paid features and platform restrictions.

For each finalist, write a concrete comparison.

```text
On the same messy input, the best current method produces ___.
Our proposed method would produce ___ because ___.
That changes the user's next action from ___ to ___.
The existing method still wins when ___.
The finding that would make us drop our idea is ___.
```

Find the strongest reason a user would ignore the product. Test whether the standard solution plus a competent prompt gets the same usable result. Explain where the new work lives in code, data, interface or distribution. “Nobody has done this” is rarely defensible. State the closest match found and the exact gap that remains.

### Separate three different bets

- **Need.** Who experiences this, what do they do now, what does it cost, and can we reach them? Look for behaviour such as repeat attempts, paid help or a home-built workaround. If the goal is delight, look for voluntary creation, return or sharing.
- **Mechanism.** Which input can we access with permission? What computation or enforceable rule changes the result? What would remain unknowable? Which failure could make the answer harmful?
- **Adoption.** Who benefits, who pays, how could the first few users be reached, and what trust or switching cost stands in the way? Treat willingness to pay as a hypothesis until tested. Give separate judgments on competition fit and durable business potential.

A published integration guide cannot establish demand. A convincing user story cannot establish feasibility. Attach the missing test to the right bet.

## Design the proof

### Write the experiment before the pitch

Pick the assumption most likely to reverse the decision. Prefer a small authorized test on representative input over a full interface. Run it when access, scope and permissions allow. Otherwise label it **planned**, name the exact missing input and choose the next useful check. Never spend money, expose private data or move funds as a shortcut to proof.

```text
Question       What would have to be true for this to be worth building?
Comparison     What would a capable person use today on the same input?
Input          Where did it come from, and who can authorize its use?
Measure        What changes, in which units, and what counts as a harmful mistake?
Pass / stop    Set a minimum worthwhile improvement and a deal-breaker before testing.
Hard case      Try missing, duplicated, stale or misleading information.
Evidence       Keep the smallest inspectable output, receipt, fixture or recording.
Decision       If it passes, build ___. If it fails, narrow to ___ or stop.
```

Set thresholds from the task's stakes and the baseline. Label invented thresholds as proposed. A small trial can disprove a mechanism or reveal a failure. It rarely establishes broad accuracy or demand.

| Product type | Useful comparison | Failure worth showing |
|---|---|---|
| Automation or agent | Manual completion, interventions, cost and incorrect actions | Missing permission, stale input or a duplicate request |
| Research or prediction | Simple rule or base rate on the same eligible cases | A weak subgroup, missing outcomes or a result that disappears on new data |
| Reconstruction or AI extraction | Human-labelled examples, omissions, false additions and review time | An ambiguous item the system leaves for correction |
| Consumer or creative app | First unaided completion, time, repeat use or voluntary sharing | A confused first-time user, denied permission or interrupted session |
| Developer tool | A clean installation and the same task with the existing SDK | A realistic error with a useful recovery step |
| Marketplace or payments | A completed exchange, verified state and settlement time | Duplicate fulfilment, lost confirmation, refund or dispute |

For data-heavy ideas, define the unit of observation, denominator, selection criteria, exclusions and collection window. Check for correlated rows, missing cases, selection bias and information from the future. Separate exploratory findings from claims tested on untouched examples. Save the plan before a confirmatory run, preserve the inputs where permitted and disclose changes, null results and weaker comparisons. If the required history cannot exist by the deadline, narrow the claim or switch projects.

### Make the hard part visible

Design a 60–90 second core demonstration inside the event's actual video limit. For a shorter limit, keep the decision and its proof. For a longer one, add context, architecture or measured results only where they help.

| Moment | What the judge sees |
|---|---|
| 0–10 s | A person at a specific moment, holding the ordinary input |
| 10–25 s | How the usual method fails or what the person cannot yet do |
| 25–50 s | One real sponsor operation and the transformation it enables |
| 50–70 s | The user acts, corrects an error or sees an unexpected result |
| 70–90 s | A record anyone can inspect and a brief failure or refusal case |

Write the opening in the user's language. State **“The moment to watch is when ___.”** A finding, a creative experience or a well-justified refusal can be the payoff. For live services, prepare a labelled replay where allowed. Make the first result easy to reach without a funded wallet, special hardware or a private API key wherever possible. Keep sample data clearly identified.

## Decide

### Check feasibility before ranking

For each finalist mark each condition **clear**, **unknown** or **blocked**.

1. The entry is eligible and the proposed work fits the build window.
2. The team can obtain the required input, consent, accounts and technology in time.
3. The strongest substitute leaves a meaningful difference on a concrete example.
4. The sponsor performs an essential job required by the track, where applicable.
5. A judge can observe and verify the main claim within the available time.

A confirmed blocker removes that version from consideration. A critical unknown earns a **test first** decision. A known problem with a specific smaller solution earns **narrow**. Do not let a total score override these checks.

### Compare survivors consistently

Use published rubric weights when supplied. Otherwise compare on the eight dimensions below. For each, give a brief reason and use **1** for weak evidence or fit, **3** for a credible but incomplete case and **5** for strong, directly relevant evidence. Use **?** for missing evidence. Intermediate scores need a reason. Never turn the result into a probability of winning.

| Dimension | Question for the reviewer |
|---|---|
| Real problem or desire | What behaviour establishes it? |
| User clarity | Could we recognize the first user and the moment they need this? |
| Sponsor fit | What output becomes unavailable or materially worse without the integration? |
| Differentiation | Where does the closest alternative produce a worse result? |
| Buildability | What must work end to end, and how many focused hours remain? |
| Demo strength | Can a stranger see the value and verify the outcome? |
| Access and reliability | Have the critical permissions, failure modes and fallback been checked? |
| Rubric fit | Which judging criteria have visible evidence? |

Where no event applies, substitute technical advantage and adoption for sponsor and rubric fit. Report time, cost range, complexity and confidence separately. When rankings are close, find the assumption that would reverse them. Prefer the cheaper decisive experiment or the stronger verified result.

**Choose one next move.** Build the smallest credible version, test one unresolved assumption, narrow the scope, or pass. Explain why the runner-up lost and what evidence would reverse the call. If none survives, give the most informative new research direction. A forced winner wastes the build window.

## Deliver

### Default answer

Lead with the discovery that changes the decision. Use simple English, define unfamiliar terms when they first matter and place dates and links beside claims. Keep internal exploration out of the answer. Give enough evidence for the builder to challenge the conclusion.

1. **The call.** Choose one move. Give the scene, why it matters now, and the strongest piece of evidence against your choice.
2. **The options.** By default show up to three distinct finalists. For a breadth request, first show a compact board up to the requested count. Give each a person, surprise, mechanism and consequence. Label unverified bets. Explain any shortfall honestly.
3. **The comparison.** For each finalist show the current method, exact gap, sponsor operation, hardest dependency, time and cost estimate, proof, first users and one thing that could kill it. Give the runner-up a fair case.
4. **The demonstration.** Write the opening line and a short sequence that a judge could follow. Specify one failure, one verifiable result and how to try it.
5. **Today's experiment.** State the time limit, baseline, pass condition, stop condition and fallback. Mark what was actually tried.
6. **Evidence and exclusions.** Compress the rules, access checks and remaining uncertainty. Show one idea that sounded attractive and the evidence that ruled it out.

For a winner review, use the requested roster instead of a shortlist. End with **What this teaches us** and three to seven concrete moves. Explain how each move could work somewhere else and where the analogy breaks. For a focused question, answer directly without forcing the full report.

### Preserve the decision

Keep one compact record with the research where convenient. Reuse a supplied project log or prior conversation when available. If a durable log is unavailable, include this block in the response when it will help the next session. Never assume another reader has access to a previous chat.

```text
Event / date / constraints
Decision and strongest reason
Already tried or rejected → underlying job + operation → reason → what would reopen it
Verified evidence → link + date + scope
Open question → cheapest test → result that changes the decision
Next session → check only what is new, uncertain or time-sensitive
```

After feedback such as “I could just call support,” identify exactly what support already solves. Look for a documented case where support lacks evidence, acts too late or cannot perform the job. If there is none, retire the problem. Do not dress it up with a new model or chain. A new request for different ideas should lead to a different search, not another list from the same examples.

### Hand off a build the team can finish

For a short event, scope one user, one primary workflow, one or two essential integrations, one success path and one consequential failure. List what to cut first. Budget for an end-to-end attempt early, then testing, deployment, judge access, recording and submission. If the essential dependency fails, take the preselected fallback or stop.

Use this file to decide what deserves work. If available, pass the chosen scope to `goated_foundation.md` for execution and `goated_benchmark.md` for evaluation. The handoff must also work alone.

```text
User and trigger → input → sponsor operation → original logic → result
First technical test | acceptance check | known blocker | fallback
Out of scope | focused hours and cost | evidence to capture | submission requirements
```

Keep technical truth in the repository. A README with setup and proof, AGENTS.md for coding instructions, PROJECT_STATE.md for verified progress and current-sprint.md for immediate work are optional tools. Use existing files where possible. Keep a human tracker lightweight. Do not create repositories, publish ideas or change external trackers without authorization.

---

## Study the cases

**Use these examples to learn questions.** Draw fresh examples for the next brief. These cases are historical evidence of design choices. They cannot establish demand for a new product or explain a judge's private reasoning.

### Seven decisions hidden inside winning products

[CoinGecko's 22 December 2026 results](https://www.coingecko.com/learn/long-tail-solana-hackathon-winners-2026) establish the placements. The links below point to specific code, tests and plans inspected in revisions dated within the December 1–15 build window. The code was read, not executed. A linked test documents intended behaviour. These revisions may differ from the deployed judging builds.

| Project | Detail worth learning | Ask this in another field |
|---|---|---|
| **Luminol** | Its [trade attribution](https://github.com/Ge0frey/Luminol/blob/bff710c1121b4485afec81dcd27c52052fa00aca/lib/rules/trader.ts) looks at balance changes. [Tests](https://github.com/Ge0frey/Luminol/blob/bff710c1121b4485afec81dcd27c52052fa00aca/tests/trader.test.ts) cover a fee payer acting for others and one swap split across pools. | When does the person named on a record differ from the person who actually acted? |
| **Lightout** | The [analysis plan](https://github.com/sejiro17/lightout/blob/a738b62d2d5c37b673e910881f78c2e43b8e936d/analysis_plan.md) discloses earlier findings that informed later choices. Its [analysis](https://github.com/sejiro17/lightout/blob/a738b62d2d5c37b673e910881f78c2e43b8e936d/scripts/weekend_analysis_v2_1.py) resamples whole weekends because many assets can move together. | How many independent events are hiding underneath thousands of rows? What did we know before the test? |
| **Underwriter** | The [pool screen](https://github.com/louissarvin/underwriter/blob/955dd8b93152915bea95ae0ac891d2d664804463/backend/src/lib/market/poolScreen.ts) checks headline figures against verifiable components and activity. [Tests](https://github.com/louissarvin/underwriter/blob/955dd8b93152915bea95ae0ac891d2d664804463/backend/src/lib/market/poolScreen.test.ts) include both suspicious examples and legitimate imbalance. | Which impressive total could be misleading? What independent detail would expose it? |
| **Owoda** | The [invoice route](https://github.com/xavierScript/owoda/blob/1e3527b5f935d2301b5ce8d0ac14d1010796a3f9/api/src/routes/invoices.ts) can recover a pending payment through its reference when the buyer loses connectivity. It checks the recipient, asset and amount before updating the invoice. | If the action succeeds but its confirmation disappears, who can reconstruct what happened? |
| **Checkify** | The [size estimate](https://github.com/alexcsl/checkify/blob/996bdc0955b82d0306f46e133ab5793684230276/packages/core/src/exitSize.ts) examines multiple quote sizes. [Tests](https://github.com/alexcsl/checkify/blob/996bdc0955b82d0306f46e133ab5793684230276/packages/core/test/exitSize.test.ts) include a bad middle quote despite a better larger quote. | Where could an average or endpoint hide the user's actual limit? |
| **VDA Ledger** | Its [calculation engine](https://github.com/SreeramaYeshwanthGowd/vda-ledger/blob/df07bc7b723721c4648732bdcad8d3d97b928a99/src/lib/tax.ts) distinguishes matched records, manual entries, estimates and unknown costs, then reports how uncertainty affects totals. | Which part of a result could the user correct, and how much would that change the answer? |
| **Dustwipe** | The [review step](https://github.com/PewDotDev/dustwipe/blob/3d1ef41f1d83b67982ebdad1dbbe9fec8888e89e/src/engine/review.ts) keeps undecided removals separate. A [test](https://github.com/PewDotDev/dustwipe/blob/3d1ef41f1d83b67982ebdad1dbbe9fec8888e89e/src/engine/review.test.ts) checks that a failed quote leaves approval blocked. | Where would treating a failed lookup as zero turn a convenience into an irreversible mistake? |

The [Consumer Apps brief](https://superteam.fun/earn/listing/long-tail-consumer-apps-with-coingecko-data) already suggested tax tools and tokenized assets. VDA Ledger focused on an exact reporting workflow. [Owndex](https://github.com/immanueljanis/owndex) describes starting from an everyday product in front of a camera. **Before rejecting a familiar category, find the smallest change that transforms who can use it, when they can act or what they can finish.**

### Earlier cases worth keeping

- [Afterlist](https://github.com/danielAsaboro/afterlist/tree/a75008e741c86c98bf152f5112f8e0be658ab3c2) recovers evidence from the background of ordinary media. Two detections in one photo can rule out a mistaken merge. Its [cloud scan path](https://github.com/danielAsaboro/afterlist/blob/a75008e741c86c98bf152f5112f8e0be658ab3c2/src/cloudscan.ts) also shows why privacy claims need a check against the actual data flow.
- [Trellis](https://github.com/Timidan/trellis/tree/bbf6410b97072ff6bd64b332f60518dcdbff9d8a) asks whether apparently separate observations add independent information. Timing can support investigation, but timing alone cannot establish copying.

### A worked transfer outside finance

**Illustrative brief.** A fictional sponsor offers timestamped video search. A film crew is about to dismantle a set. Three good takes show a hand picking up a letter, but the editor needs to cut between camera angles while the letter changes hands. A missing angle discovered tomorrow could require rebuilding the set.

**First pass.** “AI assistant for filmmakers” identifies no decision. “Search every take for the letter” still leaves the editor to inspect the same wall of thumbnails. The more useful question is whether two different angles actually show the handoff while a pickup is still possible.

**Borrow the method.** Afterlist suggests reusing footage the crew already made. Trellis suggests checking whether apparent alternatives add evidence. Luminol suggests finding the right unit to count. Here the unit is a distinct usable angle at a particular action beat. Three exports of one camera feed still count once.

**Expose the assumption.** Search can locate likely clips. It cannot guarantee that the hands are visible, that the shots cut together or that camera labels are accurate. Let the editor confirm the beat and angle. If existing camera logs and a simple table answer the question faster, drop the application.

**Smallest experiment.** Stage a ten-second handoff. Give an editor the same clips with ordinary editing tools and with timestamped candidate clips. Ask for the missing pickup. Track review time, missed gaps and unnecessary reshoot requests. Agree on the minimum time saving with the editor before testing.

| Trial input | Expected behaviour |
|---|---|
| One clear view and two exports of it | Show one confirmed angle and request review of the gap |
| Add a second camera with the hands obscured | Show the clip for review and keep the uncertainty visible |
| Add a clear second angle at the same beat | Show both timestamps for the editor to confirm |
| Remove camera identifiers | Ask for confirmation before counting independent views |

**Opening line.** “We're striking this set in ten minutes. Can we actually cut this handoff together?” Show the duplicate clips, the hidden hand, the added angle and the editor's confirmation.

**Decision — test first.** Spend 30 minutes comparing the retrieval step against ordinary search on the staged clips. Stop if a duplicate is credited as a second confirmed view, an obscured handoff is cleared automatically, or the editor sees no worthwhile improvement. A table can already count confirmed angles. The proposed value depends on finding usable moments in messy footage faster than the existing workflow. Test that retrieval step before building a video editor. This example has no verified demand, sponsor access or novelty claim.

## Check the work

### Three quick checks against weak recommendations

| Input to the research process | Expected decision | What would change it |
|---|---|---|
| A subway app that lists nearby elevator outages and travel alternatives | **Drop this pitch.** The [MTA app update](https://intercom.help/mta-app-help-center/en/articles/14128617-what-s-changed-with-the-mta-app-update) already describes both features. | Evidence of a specific unresolved trip or accessibility need, followed by a comparison against the existing flow |
| A chat bot, dashboard and AI assistant that all send the same low-balance warning | **Merge into one idea.** The person, trigger, operation and action are identical. | Show that a particular delivery channel lets a user finish a previously impossible task |
| An ingenious workflow whose only working path requires an unapproved partner API | **Test access first.** If approval falls outside the build window, narrow or pass. | A successful authorized test of the required operation, or a smaller valid scope with accessible inputs |

### Final review before sending

- [ ] The lead makes a decision the builder can act on today.
- [ ] The strongest proposal has a real scene, a concrete input and a surprising but explainable result.
- [ ] The closest alternative gets a fair test. The answer names a situation where it wins.
- [ ] The sponsor's actual contribution and its limits are visible.
- [ ] Each finalist changes a different decision or performs materially different work.
- [ ] The proof includes a comparison, a difficult case, a stopping rule and honest evidence labels.
- [ ] The recommendation survives time, cost, geography, hardware and judge-access checks, or those unknowns drive a test-first decision.
- [ ] The answer records what was ruled out and what would justify reconsidering it.

**If the recommendation still sounds interchangeable with last week's answer, return to the source of the problem. Find a different observation before writing another pitch.**
