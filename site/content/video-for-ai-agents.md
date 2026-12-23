---
updated: 2026-12-23
title: Give an AI agent a video: the AREC format
description: To give an AI agent a video, give it an AREC document: the transcript, key moments with a frame of each, and timestamps, in plain Markdown.
---

# Give an AI agent a video

AREC is an open format that makes a recording readable by AI agents: the
transcript, the key moments with a frame of each, and timestamps, in plain
Markdown. To give an agent a video, give it the AREC document for that video
instead of the video file. Claude, ChatGPT, Gemini, Claude Code, Codex,
Cursor and any other agent that reads text and images can then use it.

This page explains why a raw MP4 is a poor input for an agent, what an agent
needs from a video, how AREC packages it, and how an AREC document is
produced.

## Why a raw video does not work well

- **Many agents cannot open a video file at all.** Plenty of models take text
  and images but no video. Anthropic's vision documentation, for example,
  lists JPEG, PNG, GIF and WebP images as Claude's visual inputs, and no video
  format. In the benchmark linked below, OpenAI's Codex CLI could not take
  the MP4 as input: it pulled frames out with local tools and worked from the
  pictures alone, without the spoken words.
- **Agents that do accept video sample it.** In static processing, the
  default for Gemini models before Gemini Helium and the mode Helium uses for
  short videos, frames are extracted at 1 frame per second, with audio at
  1 Kbps. A click, a hover or a highlight that lasts a
  fraction of a second can fall between two samples.
- **The pixels do not say what matters.** Even a perfect frame does not state
  which element was clicked, what "this one" refers to, which request failed,
  or what was never captured. The agent has to infer all of it.
- **Video was the most expensive input in that benchmark.** As
  [AREC research](/research) reports, the raw-video runs used
  about 417,000 input tokens on average against 175,000 for AREC, and took more
  than twice as long.

## What an agent needs from a video

An agent acting on a video needs the parts a person takes in without thinking:

| Need | Why it matters |
| --- | --- |
| **Intent** | What the person in the video is asking for, so the agent knows the goal |
| **Timestamped transcript** | The words, each tied to the moment it was said |
| **Key moments with a frame each** | The instants that matter, each with one picture and, for a screen recording, where the pointer was |
| **Diagnostics** | For a browser recording, the console errors and failed requests, with secrets removed |
| **Capture gaps** | What was not recorded, so missing evidence is never read as proof that nothing happened |

A transcript alone keeps the words but loses what "this", "that" and "here"
point at. A folder of frames keeps the picture but loses the request. An agent
needs the two joined, with timestamps it can cite.

## How AREC packages a video

An AREC document is UTF-8 Markdown with a short identity comment at the top.
It does not contain the video. It describes it, in sections a language model
reads directly, and links to precomputed frames, so the agent never has to
decode the video itself.

The [specification](/spec) defines two profiles:

- **`recording`**, for a screen recording made by a recorder: Summary, Intent,
  Key moments (timestamps, frame links, pointer positions and the evidence
  source, such as a click or a hover), Browser diagnostics, Capture gaps and
  Transcript.
- **`imported-context`**, for an existing video such as a talk, a tutorial or
  a shared clip: Metadata, how to use the bundle, Visual gaps, Frames when the
  transcript is not enough, and the Transcript. It is written as a small
  bundle: `recording.arec`, a byte-identical `recording.md`, `manifest.json`
  with the source and hashes, `transcript.json`, and a `frames/` folder when
  frames were selected.

Every conformant 1.x reader is lenient: it reads what it understands and flags the rest,
so a document written today stays readable.

## A short sample

An imported video with one frame, trimmed:

````markdown
<!-- arec
spec_version: 1.4
profile: imported-context
-->

# Imported context: Setting up preview deployments

## Metadata
- Format: AREC (Agent Recording)
- Spec version: 1.4
- Source URL: https://www.youtube.com/watch?v=example
- Duration: 08:42

## How to use this bundle
- `recording.arec` (this file) is the canonical document; `transcript.json`
  has the raw timestamped segments.
- `frames/` holds 1 viewable image sampled from the video. Open it when the
  transcript alone does not answer the question.

## Visual gaps
- [03:12] The speaker refers to the screen: "set this option here"

## Capture gaps
- Frames are samples of the video, not every moment.
- No pointer, click or browser evidence: an imported video carries none.

## Transcript
[03:05] Open the project settings and go to deployments.
[03:12] Now set this option here, and save.

![frame at 03:12](frames/0003120.jpg)
````

At 03:12 the words alone are vague, so the document says so under Visual gaps
and places a frame at that moment. The agent reads the request and sees the
target together. A minimal recording-profile example is in the
[specification](/spec#37-example-a-minimal-hosted-document), and a
[worked example](/arec/examples/relay-design-review.arec) is available to
download.

## How to produce an AREC document

Any producer that follows the [specification](/spec) can write an AREC
document. The format is in the public domain (CC0 1.0), so a recorder, an
import tool or a script can write it without asking.
[AREC implementations](/implementations) lists the known producers, including
Clipy's command line, its Claude Code plugin and the AREC links on its hosted
recordings, with what each one sends where. To check a document, run the
reference validator in strict mode: section 4.3 of the specification,
[The reference reader](/spec#43-the-reference-reader), shows how to get it,
and section 4.4 describes the strict check. Building a producer? Open an issue
or a pull request on [GitHub](https://github.com/arecformat/arec) to be listed.

## Frequently asked questions

### What file format lets an AI agent read a video?

AREC. It is an open Markdown format that holds a video's transcript, key
moments with a frame of each, and timestamps, so any agent that reads text and
images can use the video without a video model.

### Can an agent read AREC without a plugin?

Yes. An AREC document is a Markdown file or URL. Paste the link or attach the
file; the agent needs no AREC support of its own.

### Does an AREC document replace the video?

No. The video stays where it is. The AREC document describes it and links to
the frames that matter, and its watch link points people back to the video.

## Sources

As of December 2026:

- Anthropic, [Vision](https://platform.claude.com/docs/en/build-with-claude/vision):
  supported formats are JPEG, PNG, GIF and WebP images.
- Google, [Video understanding](https://aistudio.google.com/docs/video-understanding)
  (Gemini API): static processing extracts frames at 1 FPS, with audio at
  1 Kbps and timestamps every second. It is the default before Gemini Helium,
  whose auto mode uses it for short videos.
- [AREC 1.4 specification](/spec), sections 3.3 and 3.4 (profiles) and 5
  (security and privacy, including diagnostics redaction).
- [AREC vs transcript, controlled AI coding benchmark](https://clipy.online/research/arec-coding-benchmark),
  a 20-trial synthetic benchmark run by Clipy.
