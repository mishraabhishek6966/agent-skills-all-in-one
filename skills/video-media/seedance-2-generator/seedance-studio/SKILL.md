---
name: seedance-studio
description: Guide: plan and build a Seedance-powered AI video generation workspace — text-to-video and image-to-video generation, editing, async job polling, credits, and a simple web studio. Use when the user wants to generate videos with Seedance models or build a small video-generation app around them.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# Seedance Studio

This skill covers working with Seedance text-to-video and image-to-video
models (including the smaller, faster Mini variant) and wrapping them in a
small, usable video studio. It is a guide, not a vendor SDK: adapt the API
calls to whichever provider or gateway the user actually has access to, and
never hard-code an API key.

## 1 — Choose the model and the job

| Need | Pick |
| --- | --- |
| Best quality, hero shots | Full Seedance model |
| Fast drafts, cheap iterations, previews | Seedance Mini |
| Keep a character or product consistent across shots | Image-to-video with a reference still |
| A scene from nothing but words | Text-to-video with a detailed prompt |

Typical costs are charged per second of generated video; Mini costs a
fraction of the full model. Confirm the current price with the user's
provider before promising a budget — do not quote prices from memory.

## 2 — Write prompts that work

A good video prompt has five parts, in this order:

1. **Subject** — what is in frame, and what it looks like.
2. **Action** — what the subject does, in plain verbs.
3. **Camera** — static, slow push-in, pan left, orbit, handheld, drone rise.
4. **Environment and light** — place, time of day, weather, mood.
5. **Style** — cinematic, documentary, product shot, anime, photoreal.

Example structure (write your own, do not reuse this verbatim for every
shot): "A ceramic coffee cup on a wooden table, steam rising slowly,
camera pushes in gently, morning window light, shallow depth of field,
photoreal product shot."

Rules for prompts:

- One action per shot. Two actions in one prompt usually gives you neither.
- Keep on-screen text out of prompts; generated text is unreliable.
- Describe motion with a start and an end ("begins wide, ends in close-up").
- For image-to-video, describe only the motion — the image already fixes
  the subject and the setting.

## 3 — Generation workflow

Generation is asynchronous. The reliable pattern is:

1. Submit the job with the prompt, model, aspect ratio, duration, and (for
   image-to-video) the reference image. Store the returned job ID.
2. Poll the job status on a backoff (e.g. every 5 seconds, then 10, then
   15). Do not poll in a tight loop.
3. On success, download the video to local storage and record the prompt,
   model, seed (if the provider returns one), and cost in a manifest.
4. On failure, surface the provider's error message, not a guess about it.

Keep a job manifest (`jobs/manifest.json`) with one entry per generation:
prompt, model, duration, status, output path, cost. It is the only way to
reproduce a result later.

## 4 — Editing and assembly

- Trim and concatenate clips with FFmpeg; normalise frame rate and
  resolution first so cuts do not stutter.
- Add captions and music after assembly, not per clip.
- For a "studio" app, the minimum viable surface is: a prompt box, model
  picker, aspect/duration pickers, a job list with statuses, and a gallery
  of finished videos. Auth, credits, and billing come after that works —
  do not build payments before the first video generates.

## 5 — Quality check

Before calling a clip finished:

- [ ] The subject is stable across the clip (no morphing hands, faces, or
  logos).
- [ ] The requested camera move actually happened.
- [ ] No garbled text appears anywhere in frame.
- [ ] The clip is the requested length and aspect ratio.

If a clip fails, change one thing in the prompt (usually the action or the
camera line) and regenerate — do not rewrite the whole prompt.

## Deliverables

- The generated clip(s) with the job manifest.
- The prompt used for each clip, so it can be re-run.
- A short note: model used, duration, and what to change next time if the
  result was not right.

## Rules

- Never present AI-generated footage as real footage of a real place,
  person, or product without saying it is generated.
- Keep API keys in environment variables, never in code, prompts, or files
  committed to a repo.
- Respect the provider's content policy and the rights of people whose
  likeness or work appears in a reference image.
