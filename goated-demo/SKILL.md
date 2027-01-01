---
name: goated-demo
description: Use when recording, voicing, joining or resuming a demo video of a working app, such as a hackathon walkthrough. Covers scripted browser recording with Playwright, Cartesia voiceover, wallet, phone and game clips, and the final MP4.
---

# Goated Demo

**Version 1.0 · 1 January 2027**

> Show the real app doing the one thing, at a speed a stranger can follow.

[Goated Presentation](../goated-presentation/SKILL.md) finds the story and writes the words. This gets it recorded, voiced and joined into one MP4. You need an app that already works.

**Paste this in your project**

> Use Goated Demo on this app. The demo is for [hackathon or audience], the limit is [length], and the rules are at [link]. Write the script first and stop so I can read it. Once I say yes, make the voice, record the scenes, tell me which clips I need to record myself, and join everything into one MP4.

**Coming back to it**

> Continue the demo with Goated Demo. Look in the demo folder and carry on from the first thing that's missing.

## Remember these

- **A walkthrough beats an AI-made video.** People want to see the app work.
- **Headless Chromium is a browser with no window.** Chromium is the open browser Chrome is built on. Code opens your app in it, clicks, types and scrolls, and records what happens. The tool that drives it is [Playwright](https://playwright.dev/docs/api/class-screencast).
- **It isn't your own Chrome.** It starts clean, with no logins, no extensions and no wallet.
- **The script decides everything.** The browser only does what the script says, so read the script before anything gets recorded.
- **The wallet clip is yours.** Record it yourself and have it joined in, only when the rules or the story need it.

## 1. Pick who records each scene

| Scene | Who records it |
|---|---|
| A web page anyone can open | The agent, with Playwright |
| A page behind a normal login | The agent, after you sign in once in a window it opens. Use a demo account |
| Connecting a wallet or signing | You, with a screen recorder and a test wallet |
| A phone app | You, with the phone's screen recorder |
| A game | You, playing it, with the game's sound on |

If most of the app sits behind the wallet, record the whole walkthrough yourself and let the agent do the voice and the joining.

## 2. Set up once per project

- Keep it all in a `demo` folder and out of git, because it will hold large clips, a key and maybe a saved login.
- Install Playwright and its Chromium inside that folder, so the app's own packages don't change. Install ffmpeg too. It does the joining.
- For an AI voice, make a [Cartesia](https://cartesia.ai) key and put it in `demo/.env` as `CARTESIA_API_KEY`. Never paste it in a chat or commit it.

```text
demo/
  script.md    scenes and words
  voice/       01.wav, 02.wav
  clips/       01.webm, 02.mp4
  scenes/      each clip joined to its voice
  final.mp4
```

Number everything by scene. That's how anyone can see what's missing and redo one scene without touching the rest.

**What the voice costs.** On 1 January 2027, [Cartesia's free plan](https://cartesia.ai/pricing) gave 20,000 credits a month, about 27 minutes of speech, with no commercial use. The $5 plan allows commercial use. One character is one credit. Your own voice is free.

## 3. Write the script, then stop

Read the hackathon's rules for length, format and anything the video must show. With no limit given, aim for about two minutes.

Go in this order: the problem, the main action, the proof. Write one row per scene.

| Scene | On screen | Exact words | Recorded by | Must be visible at the end |
|---|---|---|---|---|
| 01 | | | | |

Run through the actions in the real app while writing, so every button and result in the script exists. Then show it to the builder and wait for a yes.

**Builder, read it out loud.** Cut any line you wouldn't say. Check that it sells the one thing, and that every claim is something the video shows.

## 4. Make the voice before recording

The voice sets the timing, so it comes first.

1. Make one audio file per scene. Look up [Cartesia's current docs](https://docs.cartesia.ai/api-reference/tts/bytes) for the model, version and format. Use the same voice and settings throughout.
2. Listen to names, numbers and crypto words. Spell a word the way it sounds if it comes out wrong, and redo only that scene.
3. Measure each file with `ffprobe`. That's how long the scene has to fill.

Using your own voice? Record one file per scene and carry on from step 3.

## 5. Record the scenes

Put the app in the state the script starts from, with demo data that's safe to show. Load each page before recording starts, so nobody watches a spinner. One scene, one clip.

This is a starting point. Change the address, the actions and the waits to fit.

```js
import { chromium } from 'playwright';

const size = { width: 1920, height: 1080 };
const browser = await chromium.launch();
const page = await browser.newPage({ viewport: size });

await page.goto('http://localhost:3000');
await page.screencast.start({ path: 'clips/02.webm', size });
await page.screencast.showActions({
  cursor: 'pointer',
  duration: 900,
  style: { point: 'width:28px;height:28px;border-radius:50%;background:rgba(255,80,80,.5)' },
});

await page.waitForTimeout(1500);
await page.getByRole('button', { name: 'Create' }).click();
await page.getByText('Created').waitFor();
await page.waitForTimeout(2500);

await page.screencast.stop();
await browser.close();
```

- **Set the size in both places.** Without it, Playwright shrinks the video to fit 800 by 800.
- **Save as `.webm`.** Playwright's own `.mp4` uses AV1, which some players and editors can't open. The join makes a normal MP4.
- **The moving cursor is built in.** `cursor` needs Playwright 1.61 or newer, and `style` needs 1.64. Setting only `point` keeps the button labels off the video.
- **Wait for the result, then hold it** for two or three seconds so people can read it.
- **Make small things big.** If text is hard to read at phone size, zoom the page in and record again.
- **Keep it real.** No fake results. If you cut a long wait, say so on screen. Label testnet and sample data.

**For the clips you record yourself:** record at 1920 by 1080 if you can, turn notifications off, close other tabs, and use a test wallet with nothing in it that matters. Never show a recovery phrase or private key. Hold still for two seconds at the start and end, then save the clip in `clips` with its scene number.

## 6. Join everything

Give every scene the same shape first, or the join will break. The length is whichever is longer, the clip or the voice. If the voice is longer, the last frame stays on screen.

```bash
ffmpeg -y -i clips/02.webm -i voice/02.wav -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30,format=yuv420p,tpad=stop=-1:stop_mode=clone[v];[1:a]loudnorm=I=-16:TP=-1.5,aresample=48000,apad[a]" -map "[v]" -map "[a]" -t LENGTH -c:v libx264 -crf 18 -c:a aac -ac 2 scenes/02.mp4
```

List the scenes in order in `list.txt`, one `file 'scenes/02.mp4'` per line, then join them.

```bash
ffmpeg -y -f concat -safe 0 -i list.txt -c copy -movflags +faststart final.mp4
```

- **No voice in a scene?** Use `-f lavfi -i anullsrc=r=48000:cl=stereo` as the second input, drop the whole `[1:a]` part and map `1:a`. Running `loudnorm` on silence fails.
- **The clip's own sound** is dropped here. For a game, mix it in quietly under the voice.
- **A phone clip** comes out as a thin strip with black sides. Put it next to the app or a plain title instead.
- **A last frame frozen for more than a few seconds** looks broken. Record that scene again with longer holds.

Music, captions and zooms can go on afterwards in CapCut.

## 7. Watch it like a judge

The agent checks the length, size and sound, and looks at a frame from every scene. Then the builder watches the whole thing once with sound and once on mute, on a phone.

- Is the app doing something real in the first 20 seconds?
- Can you read the result before the cut?
- Do the words match what's on screen?
- Is anything private showing, such as an email, a key, a balance or another tab?
- Is it under the limit, and does the link open in a browser that isn't signed in?

Fix only the scenes that fail, then join again. Uploading and submitting stay with the builder.
