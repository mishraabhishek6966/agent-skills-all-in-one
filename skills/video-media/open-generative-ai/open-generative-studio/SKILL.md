---
name: open-generative-studio
description: Use an open, multi-model generative studio to make AI images and videos across many models and studios — image, video, audio, lip sync, and cinema-style workflows — without being locked to one vendor's subscription. Use when the user wants to compare models, run many kinds of generation in one place, or build their own branded studio.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# Open Generative Studio

A working method for using a multi-model generative platform as a studio:
many image and video models, many styles, one workflow. The point is
choice — pick the right model per shot instead of forcing one model to do
everything.

## 1 — Know the studios

A full generative studio usually splits into:

- **Image** — text-to-image and image-to-image across many models.
- **Video** — text-to-video and image-to-video (see also
  `seedance-studio` for Seedance-specific prompting).
- **Audio** — voiceover, music, and sound effects.
- **Lip sync** — animate a still portrait with audio.
- **Cinema / workflows** — chained steps (image → video → upscale →
  captions) saved as a reusable recipe.

Start with one studio per task. Do not try to learn all of them in one
session.

## 2 — Pick a model per job, not per habit

For each generation, decide on three axes:

1. **Quality vs speed vs cost** — the best model is rarely the cheapest;
   draft with a fast model, finish with a good one.
2. **Style fit** — photoreal, illustration, anime, product, cinematic.
   A model that is great at portraits may be poor at architecture.
3. **Control** — does the job need a reference image, a pose, or a
   consistent character? If yes, pick a model that accepts that input.

Record the model used for every asset. "It looked good" is not a recipe;
the model name plus the prompt is.

## 3 — A reusable generation workflow

1. **Brief** — one sentence: what the asset is for and where it appears.
2. **Draft** — generate 3–4 variations with a fast model. Pick the best
   direction, not the best image.
3. **Refine** — re-run the winner with a better model, tighter prompt, and
   the right aspect ratio.
4. **Finish** — upscale or clean up only the chosen asset.
5. **Log** — save the prompt, model, seed, and output path in a manifest
   (`generations/manifest.md`) so the result can be reproduced.

## 4 — Chaining models into a video

A common chain that works well:

- Still image (image studio) → motion (video studio, image-to-video) →
  voiceover (audio studio) → lip sync if there is a face → captions and
  music (edit) → export.

Check each step before chaining the next one. A bad still becomes a bad
video; do not spend video credits fixing an image problem.

## 5 — If the user wants their own branded studio

The same workflow can be wrapped in a white-label product: their logo,
colours, domain, and pricing, with the model providers handled behind the
scenes. Before promising that, confirm:

- Which models the provider actually offers (lists change).
- How billing works (per generation, per second, subscription).
- That API keys and user data stay with the user's own account, not shared.

Do not quote prices or model availability from memory — check the
provider's current pages.

## Rules

- Never present generated images or video as real photographs or real
  events.
- Keep API keys in environment variables, never in code or prompts.
- Respect content policies and the rights of people in reference images.
- Credit the model or platform when the user publishes work made with it,
  if the platform's terms ask for it.
