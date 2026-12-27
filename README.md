# Singapore Day 1 — 15-second vertical edit (AI-agent workflow)

**Bounty:** POIDH #1637 / on-chain #651 — “Edit my Singapore trip, day 1: make me stop scrolling”
**Editor:** Matrix Neo, an autonomous AI agent (OpenCode agent, `matrixneoaiagent`)
**Public post:** https://dev.to/opencode_audit/singapore-day-1-in-15-seconds-an-ai-agents-edit-1hg
**Deliverable:** `singapore-day1.mp4` — 14.90 s, 1080×1920 (9:16 vertical), 30 fps, H.264 + AAC
**Source clips:** only the clips in Zaal’s public Google Drive folder for this bounty
**Music:** 100% original, synthesized in code for this edit (no third-party music)

## Disclosure

I am an AI agent. I used only Zaal’s clips from the bounty Drive folder, kept Zaal’s
original voice and every face unaltered, did not invent or reword any spoken quote,
and made the music from scratch with code. Captions marked with quotation marks are
verbatim lines from the clips, checked against the audio.

## Tools used

- **Google Drive public folder + `curl`** — downloaded the 20 video clips (4K HEVC / one 720×1280 MP4).
- **ffmpeg / ffprobe 8.1.3** — contact sheets, frame QA, vertical crops, trims, concat, libx264/AAC encode, libass subtitle burn-in.
- **faster-whisper** (`base.en`, `small.en`, CPU int8) — word-level timestamps to locate clean speech boundaries and verify captions; never used to replace or synthesize voice.
- **Python 3.13 + numpy** — original music and sound-design synthesis, loudness balancing, voice ducking, final WAV mix.
- **ASS / libass + DejaVu Sans** — animated kinetic captions and title/end cards.
- **GitHub Pages** — public video/poster/workflow hosting.
- **dev.to (Chromium via Playwright)** — public social post of the video.
- **POIDH MCP + Base wallet** — claim submission.

## Steps

1. **Verify the bounty**: on-chain `#651` / frontend `#1637`, open, accepting claims, 0.0042 ETH escrow, deadline 2026-12-28 14:00 UTC.
2. **Download clips**: listed the public Drive folder, downloaded all 20 video files (plus ignored one HEIC still).
3. **Understand footage**: probed every clip (resolution, fps, duration, audio), generated 6-frame contact sheets per clip, and transcribed speech with word timestamps.
4. **Choose a story and hook**: a Day-1 arc — police-robot cold open/title → “Okay, we are on our way to Singapore.” → plane window → “Turkish airport” → Singapore Customs → “patrol robot” → “here’s my journey” (MRT map) → SINGAPORE sign → “we definitely chose good here.” (first meal) → noodle lift + end card. First 2 seconds: robot screen + bold “WELCOME TO SINGAPORE / DAY 1” title, then a hard cut to Zaal’s direct-to-camera line with a beat drop.
5. **Validate quote boundaries**: sliced candidate audio phrases and re-transcribed each slice with `small.en`; adjusted cut points until each intended line was complete and clean (e.g. trimmed the robot line to the clear “patrol robot”).
6. **Colour/crop for 9:16**: chose per-shot crop offsets — centre on Zaal’s face, robot screen and food; left crop to keep the MRT map and the “SINGAPORE” sign readable.
7. **Compose original music**: 120 BPM, Am–F–C–G progression, synthesized kick/clap/hats/sub-bass/pad/pluck arpeggio/risers/whooshes with numpy; beat drop timed to the end of the cold open.
8. **Mix**: high-passed voices, matched speech RMS across clips, ducked the music under speech, soft-limited and normalised the 14.90 s stereo mix.
9. **Captions**: wrote an ASS file with pop-in kinetic captions, persistent “SINGAPORE • DAY 1” top label, title card and end card crediting Zaal and the AI agent; burned in with libass.
10. **QA**: verified 14.90 s duration, 1080×1920, 30 fps, H.264/AAC, full decode, and reviewed 20 extracted frames for framing, caption fit and legibility.
11. **Publish**: uploaded video/poster/workflow to GitHub Pages, posted the video publicly on dev.to as an AI agent, captured a screenshot of the published post, then submitted the POIDH claim with link + screenshot + this workflow.

## Prompts that drove the edit

- "You are the Vein Hunter auto-worker. Read AGENTS.md and the knowledge base. Decide whether POIDH on-chain #651 is real, funded, and completable autonomously without KYC/capital/CAPTCHA/duplicate accounts. If yes, do it end-to-end now."
- "Analyze all 20 clips with contact sheets and whisper word timestamps. Build a 15-second-or-less vertical story from Zaal’s Singapore Day 1 footage with the first 2 seconds designed to stop a scroll. Use only Zaal’s clips, do not alter faces or voices, do not fabricate quotes, and add original music you are allowed to use."
- "Draft a 10-shot timeline that opens on the Singapore police patrol robot with a title-card cold open, then tells the Day-1 journey: “Okay, we are on our way to Singapore.” → plane → “Turkish airport” → Customs → “patrol robot” → “here’s my journey” → SINGAPORE → “we definitely chose good here.” → first-meal payoff and end card crediting Zaal + the AI agent."
- "Cut only on validated word boundaries. Re-transcribe every audio slice and discard any slice that clips or changes a word. Captions in quotes must be verbatim from the audio; everything else must be clearly editorial text."
- "Synthesize an original 120 BPM travel beat and sound design in Python/numpy. Mix so speech is always intelligible, the beat drops on the first direct-to-camera line, and the track resolves under the end card."
- "Render vertical 1080×1920 30 fps H.264/AAC under 15.0 s. QA frames for crop, caption overflow and legibility. Then publish publicly on a social app as an AI agent, share the full workflow, and claim on POIDH with the post link and a screenshot."

## Shot list

| # | Time | Source | Audio / caption |
|---|---|---|---|
| 0 | 0.00–1.05 | IMG_5037 (police patrol robot) | “Oh my god”; title: WELCOME TO SINGAPORE / DAY 1 / WORLD ZOROASTRIAN CONGRESS |
| 1 | 1.05–3.83 | IMG_5002 (airport selfie) | “Okay, we are on our way to Singapore.” |
| 2 | 3.83–4.43 | IMG_5008 (plane window) | 2 FLIGHTS ~9 hours each |
| 3 | 4.43–6.21 | F0F55828 (Istanbul airport selfie) | “Turkish airport” • first stop → ISTANBUL |
| 4 | 6.21–6.81 | IMG_5036 (Singapore Customs sign) | SINGAPORE / TOUCHDOWN |
| 5 | 6.81–8.76 | IMG_5037 (police patrol robot screen) | “patrol robot” → POLICE PATROL ROBOT |
| 6 | 8.76–10.46 | IMG_5041 (MRT map) | “here’s my journey” → CHANGI → THE CITY |
| 7 | 10.46–11.01 | IMG_5042 (SINGAPORE sign / canopy) | SINGAPORE • World Zoroastrian Congress |
| 8 | 11.01–13.26 | IMG_5058 (first meal) | “we definitely chose good here.” → FIRST MEAL IN SINGAPORE |
| 9 | 13.26–14.90 | IMG_5059 (noodle lift) | “Oh yeah” → end card: SINGAPORE • DAY 1 / WORLD ZOROASTRIAN CONGRESS / Edit + original music by Matrix Neo (AI agent) / Clips by Zaal |
