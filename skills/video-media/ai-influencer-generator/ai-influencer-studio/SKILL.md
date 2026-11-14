---
name: ai-influencer-studio
description: Create a consistent virtual AI influencer — persona, look, voice, and talking videos — and plan a content schedule around it. Use when the user wants to build an AI persona for social content with free or open-source tools.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# AI Influencer Studio

A repeatable way to create a virtual influencer: one consistent persona,
one consistent look, one consistent voice, and a pipeline that turns a
script into a finished talking video.

## 1 — Design the persona first

Before generating any image, write a one-page persona sheet:

- **Name, age range, and role** (e.g. "Maya, 26, home-workout coach").
- **Personality in three adjectives** and one thing the persona would
  never say.
- **Niche and audience** — one topic, one audience. A persona for everyone
  is a persona for no one.
- **Visual anchors** — hairstyle, signature colour, usual setting, framing
  (head-and-shoulders, waist-up). These anchors are what make the character
  recognisable across posts; write them down and reuse them verbatim.
- **Voice notes** — pace, energy, accent or tone, and a sample sentence.

Save this as `persona.md`. Every later generation refers back to it.

## 2 — Create a consistent look

1. Generate a base portrait from the persona sheet. Pick the best one and
   declare it the **reference image** — all future images are variations
   of this one, not fresh generations.
2. For new posts, use image-to-image or a reference-image workflow with the
   same visual anchors and the same seed when the tool supports it.
3. Check consistency before publishing: same face shape, same hair, same
   signature colour. If a generation drifts, regenerate from the reference
   image rather than accepting the drift — drift compounds across posts.

## 3 — Voice

- Pick one text-to-speech voice and stick to it. Record the voice ID and
  settings (speed, pitch) in `persona.md`.
- Write scripts in the persona's voice: short sentences, the persona's
  catchphrases, no words the persona would never say.
- Generate audio per paragraph so a script fix only re-records one chunk.

## 4 — Animate: script to talking video

Pipeline, in order:

1. Script (from the persona sheet) → 2. Voiceover audio → 3. Still portrait
   (reference image, or a fresh on-topic still) → 4. Lip-sync animation
   (audio + still → talking video) → 5. Captions and light editing →
   6. Export for the target platform (9:16, under 60 seconds for Shorts).

Check the output for the usual failure modes: lips out of sync, frozen
eyes, distorted mouth on certain sounds, audio drift over long clips.
Short clips hide these problems better than long ones; keep talking
segments under 30 seconds.

## 5 — Publish on a schedule

- Batch-produce: write 5–7 scripts in one sitting, generate all audio,
  then all videos. Context-switching between writing and rendering is
  where the time goes.
- Post at a fixed cadence the user can sustain (e.g. three times a week)
  rather than a burst followed by silence.
- Keep a content log (`content-log.md`): date, topic, hook, video file,
  and what performed. Repeat what worked; do not repeat what did not.

## Rules

- Label AI-generated influencer content as AI-generated where the platform
  asks for it, and never present a virtual persona as a real person.
- Do not clone a real person's face or voice without their permission.
- Do not use the persona to make claims about real products, health, or
  money that are not true — a virtual influencer is still a publisher.
- Keep the persona sheet, reference image, and voice settings together in
  the project so the character survives a change of tools.
