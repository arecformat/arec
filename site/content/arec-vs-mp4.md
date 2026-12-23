---
updated: 2026-12-23
title: AREC vs MP4, transcript and JSON for AI agents
description: Which file format should an AI agent get for a recording? MP4, MP4 with captions, JSON event logs and AREC compared, with benchmark results.
---

# AREC vs MP4, transcript and JSON

AREC is an open format that makes a recording readable by AI agents: the
transcript, the key moments with a frame of each, and timestamps, in plain
Markdown. One way to give an agent a screen recording is an
MP4, plus a JSON file of events, plus a timestamped transcript. AREC is that
bundle with a specification, so every producer writes it the same way and
every agent reads it the same way.

## The short answer

Give the agent an AREC document. Keep the MP4 for people. A video file needs a
video model or local tools to pull frames out, and either way the agent works
from sampled pictures, without the pointer position, the clicks and the exact
timing as data. A transcript keeps the words but not what
they point at. A JSON event log keeps the events but not what the person
asked for. AREC joins all three in a form a language model reads directly.

## Comparison

| Property | MP4 | MP4 + captions (VTT) | JSON event logs | AREC |
| --- | --- | --- | --- | --- |
| **Readable without a video model** | No | The captions only; the picture still needs a video model | Yes, but often large and with no fixed schema | **Yes, plain Markdown** |
| **Timestamps** | In the container, not readable as text | One per caption cue | One per event | **On every transcript line, key moment and frame** |
| **Visual evidence** | Every frame, unlabeled | None beyond the video | No pixels; clicks and page events if the logger records them | **A precomputed frame per key moment, with pointer position and evidence source** |
| **Intent** | In the audio | The words, without what "this" or "that" points at | None | **Intent and Requested changes sections; key moments add timestamped frames and pointer evidence** |
| **Redaction of sensitive diagnostics** | Whatever was on screen | Not applicable | No rule; depends on the tool (a HAR file can keep headers and cookies) | **Required: no headers, bodies, cookies, tokens or raw query values** |
| **States what was not captured** | No | No | No | **Yes: a required completeness statement (Capture gaps or equivalent)** |
| **Open license** | ISO/IEC standard; common codecs such as H.264 are licensed through patent pools | W3C specification | JSON is an open standard; each event schema belongs to its tool | **Specification, schema and fixtures CC0 1.0; validator MIT** |

AREC does not replace the other files. A recorder keeps its video, and the
AREC document links to the frames that matter, summarizes the diagnostics
that matter, and points people back to the video through its watch link.

## Why "MP4 plus JSON plus a transcript" is not enough

Three loose files leave the agent to do the joining, and nothing says how:

- **No join between words and targets.** The transcript says "make this one
  primary" at 0:18; the event log has a click at 0:17.6. Nothing states that
  they are the same request. An AREC producer can write the request beside
  its key moment.
- **No shared structure.** Every tool names its fields and files differently,
  so an agent, a prompt or a test written for one producer breaks on the next.
  AREC fixes the sections, the fields and their meaning in a
  [specification](/spec), with a [JSON Schema](/schema/arec-1.4.schema.json)
  for the machine-readable parts.
- **No rule for missing evidence.** An empty event log can mean nothing
  happened or nothing was recorded. An AREC document has to say which.
- **No rule for secrets.** Raw browser logs carry cookies, tokens and request
  bodies. An AREC producer must strip them before writing the document.
- **The agent still needs the frames.** Without a picture of the moments
  that matter, the agent either decodes the MP4 or guesses. AREC links one
  precomputed frame per key moment, so no video tools are needed.

## What the benchmark shows

Clipy, the screen recorder where AREC started, ran a 20-trial synthetic
benchmark: a 44-second recorded design review asking for six changes to a web
page, given to a coding agent (OpenAI's Codex CLI) five times in each of four
forms and graded blind against a 12-point rubric.

| What the agent received | Mean score (of 12) | Fully completed | Mean input tokens |
| --- | --- | --- | --- |
| **AREC document** | **11.8** | **4 of 5** | **175,000** |
| Complete written spec | 11.0 | 1 of 5 | 69,000 |
| Transcript only | 5.8 | 0 of 5 | 78,000 |
| Raw video (MP4) | 2.4 | 0 of 5 | 417,000 |

The agent could not take the MP4 as input, so it extracted frames with local
tools and worked without the spoken requests. With the transcript it got the
words, but never got the headline, the menu item or the reordering, three of
the changes that were shown on screen rather than spoken.

A second study cuts the other way for video. On a design review recorded with
a production recorder, the processed MP4, inspected with local video tools,
also completed 5 of 5 attempts, the same as AREC with its linked frames. The
transcript alone completed none. Given tools to pull frames out, the agent
could work from the video; AREC gave it the same frames with no video tools.

Read these numbers with their limits: five runs per arm, one synthetic task,
one agent, and a study run by the team that started the format. The methods,
prompts, every submission and the grader are published so anyone can rerun it:
[AREC vs transcript, controlled AI coding benchmark](https://clipy.online/research/arec-coding-benchmark).
The second study, and a wider comparison with captions, HAR files, session
replays and test traces, are on the [research](/research) page.

## How to get an AREC document

- From a screen recorder that writes AREC, such as Clipy, whose hosted
  recordings have an AREC document at the share link with `.arec` appended.
- From any existing video with an import tool, such as Clipy's command line
  or its Claude Code plugin. [AREC implementations](/implementations) lists
  the known producers and what each one sends where.
- From your own producer, checked with the
  [reference validator](/arec/validate.mjs) and the
  [conformance fixtures](/arec/fixtures/index.json).

## Frequently asked questions

### What file format lets AI agents read a screen recording?

AREC (Agent Recording). It is an open Markdown format that carries the
transcript, the key moments with a frame of each, the person's requests,
redacted browser diagnostics and a statement of what was not captured, all
with timestamps.

### Can an agent read an MP4 directly?

Some can and many cannot. Models without video input need the frames pulled
out first; models with video input usually sample frames. Either way the
agent loses pointer positions, clicks and the exact timing that an AREC
document states as text.

### Is a transcript enough?

Only when everything that matters is spoken. In the benchmark above, the
transcript scored 5.8 of 12 because it kept the words but not what "this" and
"that" pointed at.

## Sources

As of December 2026:

- Anthropic, [Vision](https://platform.claude.com/docs/en/build-with-claude/vision):
  JPEG, PNG, GIF and WebP image inputs.
- Google, [Video understanding](https://aistudio.google.com/docs/video-understanding)
  (Gemini API): static processing extracts frames at 1 FPS, the default before
  Gemini Helium; its auto mode uses it for short videos.
- W3C, [WebVTT: The Web Video Text Tracks Format](https://www.w3.org/TR/webvtt1/).
- [AREC 1.4 specification](/spec).
- [AREC vs transcript, controlled AI coding benchmark](https://clipy.online/research/arec-coding-benchmark),
  a 20-trial synthetic benchmark run by Clipy.
