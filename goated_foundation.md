---
name: goated-foundation
description: Use when starting, continuing, fixing, untangling or shipping a build. Gives the code a shape that stays easy to change, holds it there with one check after every change, and gets it past a judge and a real user.
---

# Goated Foundation

**Version 2.1 · 2 January 2027**

> A stranger should be able to run it, poke it and change it without asking you anything.

[Goated Research](./goated_research.md) picks what to build. This gets it built. Say “Use Goated Foundation on this repo” and what you want.

| You want to | Start at | Finished when |
|---|---|---|
| Start something new | Step 1 | Someone who isn't you got through it online |
| Add to it | Step 5 | The new thing works, the old things still do and `check` passes |
| Fix a bug | Step 5, once you can make it happen on purpose | The same steps pass, and that case is now a test |
| Untangle a mess | Step 7 | The worst action is clean and nothing else moved |
| Submit or release | Step 8 | A stranger got through it from a cold start |

**Coming to a build that already exists?** Run it before reading its notes, and trust what it does over what they say. Follow the main action from the screen to where its data lives and back. Write down what's already broken.

The repo's own instructions and habits come first. If the agent already has skills for planning, testing or debugging, let them do that. This file decides the shape, the order and what counts as finished. Look up the current docs for every tool, since memory is out of date. Keep changes you didn't make. Get a yes before spending, publishing or deleting.

A working demo beats clean code nobody sees. The shape is here so you can still change things on the last night. When time runs short, cut features, then polish, then tidiness. Never cut step 8.

## 1. Write five lines first

```text
The one thing   The action this gets judged on, with the hard part or sponsor inside it
The truth       For each kind of data, the one place that owns it
Never           Two or three things that mustn't happen, whatever goes wrong
Proof           What we'd show a doubter, and where they can check it themselves
Stop if         The result that ends this plan, and what we'd do instead
```

“Handle errors” isn't a Never. “If payment times out, the order stays open and can't be paid twice” is, because you can test it.

Put these lines, the table in step 3 and the `check` command in the project's instruction file, and stop there. Those files [add cost and help little](https://arxiv.org/abs/2602.11988), so every extra line has to earn its place.

<a name="a-first-build-with-an-uncertain-dependency"></a>

## 2. Build the thinnest real path

Only one part gets to be new. Everything around it should be boring and familiar.

1. **Call the scary part for real.** A tiny script, a normal input and a nasty one. Save the actual replies, since the tests will need them.
2. **Put the plainest screen on it.** One button, one result.
3. **Get it online that day.** Things that only break online should break now.
4. **Make it fail.** Bad input, dead service, refused permission. Fix what the user sees.
5. **Then widen.** One feature at a time, each finished before the next.

If the first one fails, you found out cheaply. Go to “Stop if”.

**The decoration test.** After every work session, ask what got added to the one thing. Two sessions of nothing means stop decorating.

**Own one piece.** If Research picked a part for the builder to own, they write it. The agent explains and reviews.

## 3. Give it a shape

Four kinds of code. Each does one job and only uses what's listed.

| Kind | Job | Can use |
|---|---|---|
| **Rules** | Decide who's allowed, how much and what comes next. No network, storage, clock or screen | Nothing |
| **Doors** | Reach outside. One per service, and the only place that knows the service exists. Checks what comes back, gives up in time, and returns plain data or a named failure | Rules |
| **Actions** | Do or load one thing for the user, step by step | Rules, doors |
| **Screens** | Show what's true and call actions. Pages, bots, commands, API routes and agent tools all count | Actions |

```text
rules/     booking        decides
doors/     payments  db   one per outside service
actions/   makeBooking    one per thing a user does
screens/   BookingPage    shows
start      reads settings, opens doors, stops clearly if one's missing
```

A small build can be five files. Keep your framework's own folders if it has them, because the direction matters more than the names.

- **Hand each action its doors**, so a test can hand it pretend ones.
- **Name the states.** An order is open, sent, paid or cancelled, and only an open one can be sent. One list, kept in rules, replaces a pile of true or false flags that can disagree.
- **Let the strongest place decide.** If a contract, device or provider enforces a rule, it lives there. The app can warn early and never overrules it. If a rule has to run in two places, test both against the same examples.
- **An AI model is a door.** What it says is only text. Rules decide what happens next.

That's how you swap a dead provider in one file, test the money without a wallet and show a judge the sponsor's call in one hop.

## 4. Keep these five

1. **One truth.** Every fact has one owner. The rest are copies you could delete and rebuild. After an action, read the result back from the owner, and never write the same change into three places by hand. *Wipe the copies and reload. Everything should come back.*
2. **No pretending.** If an ID, price or result can't be read, say so and wait. Never fill in a guess and carry on. Sample data sits behind a switch, wears a label and never mixes with real rows. *Block the service. Nothing should still look real.*
3. **Locks live with the data.** Whatever reaches the browser belongs to everyone, public keys included. The place that stores the data has to check permission, because hiding a button protects nothing. *Skip the screen and try to read, then change, someone else's row.*
4. **One of everything.** Search before writing. When something new replaces something old, the old one goes in the same change. No “v2”, “new” or “final”, and no template leftovers. *Nothing in the repo is unused.*
5. **Failures speak.** Show it, log it or pass it on. If ignoring one is right, that line says why. *Cause each failure you know about and find where it shows up.*

### Smart contracts

- Before writing tokens, transfers, permissions or cryptography, check established libraries for the target chain. Prefer compatible, audited releases of [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/) for Solidity, [OpenZeppelin Stellar Contracts](https://docs.openzeppelin.com/stellar-contracts/) for Soroban, or an equivalent. Pin the version, import without modifying the library, and check its audit scope and chain compatibility. Explain any custom replacement.
- Give contracts only the privileges they need. Test unauthorized calls, accounting and balance invariants, double settlement, reentrancy where applicable, and recovery. An audited dependency does not make the assembled contract audited.
- For a deployed contract, link the network, address, matching source and reproducible tests in the project notes. Verify the source on a block explorer where supported. Disclose privileged roles, upgrade powers, audit status and known limitations.

## 5. Make every change the same way

1. Find what already does this, or nearly does.
2. Say what should happen and what mustn't. For a rule or a bug, write that as a failing test.
3. Make the smallest change that does it.
4. Run `check`, then use it like a user would.
5. Fix what you touched, worst first. Delete whatever this change made useless.
6. Commit with a plain sentence. The main branch always runs.

If two fixes fail, stop patching. Go back to the last good commit, write down the two likeliest causes and run the one test that tells them apart.

### Build `check` in the first hour

One command, made from tools the project already has, plus a small script where they fall short. It takes seconds and prints the file and line, worst first.

- **Does it work?** Types, tests, build.
- **Is it in shape?** Rules import nothing and never touch the network or the clock. Each service is reached through one door. Screens only call actions. Nothing is unused. No failure vanishes, including ones caught with only a comment or turned into an empty value. Then the functions you changed with the most ifs, loops and other forks. Past ten or so, simplify or say why.
- **Is it safe to show?** No secrets in the code or its history. Every setting the code reads is in the example file.

Once it passes, plant one of each mistake and watch it get caught. A check that has never failed proves nothing.

Run it after every change, automatically if your tools allow, and on every push. Good instructions give you a cleaner first version, but the code still [gets worse at the same speed](https://arxiv.org/abs/2603.24755) with each feature. Showing the agent its most tangled code after each change [kept it simpler](https://arxiv.org/abs/2611.23817). Chasing test coverage didn't. Simple isn't the same as correct, so you still need the tests.

Don't chase a perfect score. One tangle cut into pieces that only make sense together is the same tangle in more files.

## 6. Try to break it

Run the rows your build can hit. Each one that breaks becomes a test.

| Do this | It should |
|---|---|
| Tap twice, retry, use two tabs | Happen once |
| Have two people do it at the same second | Give each their own result, never “the latest” |
| Refresh or close halfway | Come back to what's really true |
| Make a service slow, dead or vague | Say so, and find out what happened before trying again |
| Send nothing, far too much, or nonsense | Keep what was typed and explain the fix |
| Come in as a stranger, then a second user | Never show or change what isn't theirs |
| Wrong network, refused signature, no money | Give the next step, with sent, confirmed and failed looking different |
| Feed the AI a lie or hidden instructions | Never move money, open access or delete on its word |
| Hammer the button and your paid keys | Hit a limit before your bill does |
| Old phone, bad signal, keyboard only | Still finish the one thing |

## 7. Untangle what's already a mess

Don't rewrite the whole thing. A half-finished rewrite leaves you two messes.

1. Write one test that drives the one thing from outside, with a pretend wallet and pretend services. Run it with everything up, then with something down.
2. Build `check`. It'll fail everywhere, so save today's counts and have it fail only when one goes up.
3. Delete what's unused and run that test again. It's the cheapest win there is.
4. Pick the action that hurts most and write down who owns each fact it touches.
5. Move its decisions into rules, its outside calls behind doors and its steps into one action. The screen only calls it.
6. Lower the saved counts, commit, stop. Do the next one when you're about to change it anyway.

## 8. Let a stranger judge it

Ten minutes, with someone who's never seen it. If nobody's around, use a fresh agent in an empty folder with only the link.

1. **Cold open.** On a phone, in a private window, with no wallet. Do they get it in thirty seconds, and can they do the one thing?
2. **Clean copy.** Download it and follow the README word for word. It installs with locked versions, runs, and passes its tests without your private settings. Tests that need real keys say so and skip.
3. **Find the hard part.** From the README to the line that calls the sponsor in under a minute, with a real result they can open.
4. **Same thing.** The code in the repo is the code that's live, contract source included.
5. **Pull a cable.** Kill a service halfway. The demo says what happened and has a way through.
6. **Sweep.** Template names, sample contracts, pretend data, secrets, and promises in the README that aren't in the code.
7. **Three questions.** Why this way? What breaks first? What isn't finished?

The builder answers those three in their own words, without the agent. Learn whatever you can't explain, or take it out. Say the weak spot before they find it.

## 9. Ship it

- **Read the live rules again**, on earlier work, AI use, commits and the deadline. Commit as you go. One giant commit looks like it was built somewhere else.
- **Stop adding with a fifth of the time left.** Tag what you submit and check that it's what's live. Record the path while it works.
- **Do the one thing on the live version.** If it's wrong, go back to the last good version first and ask why second.
- **Changing real people's data?** Add the new shape beside the old, move a copy, compare, switch, then delete. Try the way back before you need it.
- **Keep it alive.** Judges and users both come back.

## 10. Hand it on

One short block in the README or the project's notes, updated whenever the truth changes.

```text
Works     What a user can do today, and the commit it was true on
Proof     How to see it yourself, and whether it was live, a test network or simulated
Broken    What failed, and what nobody has tried
Keep      The decision that looks wrong but isn't, and why
Next      The first thing to do, and how you'll know it worked
```

Give [Goated Benchmark](./goated_benchmark.md) the same block when you want it scored.

When something breaks that this file should have caught, write it in your private log. Change a step here only after the same miss twice, and cut as many words as you add.
