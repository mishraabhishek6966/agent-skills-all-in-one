---
name: deer-flow-guide
description: Understand and use a multi-agent deep-research platform — coordinator, planner, researcher, coder, and reporter agents working together — and run it for research reports, slide decks, and small web apps. Use when the user wants an agentic research workflow rather than a single chat answer.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# DeerFlow Guide

A guide to working with a multi-agent research platform: instead of one
model answering directly, a team of specialised agents plans, searches,
writes code, and assembles a report. The same pattern can be run with the
platform itself or reproduced with any agent framework.

## 1 — The agent team

| Agent | Job |
| --- | --- |
| Coordinator | Takes the request, decides the plan, hands work out |
| Planner | Breaks the question into research tasks with a sequence |
| Researcher | Searches, reads, and extracts from live sources |
| Coder | Runs code, makes charts, builds small tools or pages |
| Reporter | Writes the final report, deck, or web page from the evidence |

No agent works from memory alone for facts: the researcher supplies
sources, and the reporter cites them.

## 2 — A research run, step by step

1. **Brief.** The user states the question and the deliverable: a report,
   a slide deck, a podcast outline, or a small web app.
2. **Plan.** The planner writes a short plan: sub-questions, which sources
   to try first, and what "done" looks like. Show the plan to the user if
   the job is large.
3. **Research.** The researcher works the plan in rounds (see
   `open-deep-research` for the search discipline): landscape, depth, then
   the counter-position.
4. **Build.** The coder turns numbers into charts and, if asked, assembles
   a simple page or deck from the findings.
5. **Report.** The reporter writes the deliverable from the evidence only,
   with citations. Anything without a source is labelled as an open
   question.

## 3 — Configuration that matters

- **Models:** a strong reasoning model for planning and reporting, a fast
  model for extraction. You do not need the most expensive model for
  every step.
- **Search:** at least one web search provider and one page-extraction
  provider, with keys in environment variables.
- **Tools:** web search, page fetch, a Python sandbox for charts and
  analysis, and file writing for the deliverable.
- **Limits:** a maximum number of research rounds and a time budget, so a
  hard question ends with a partial report instead of running forever.

## 4 — Output types

- **Research report** — the default; see the citation rules in
  `open-deep-research`.
- **Slide deck** — one idea per slide, numbers on the slide that carries
  them, sources on the final slide.
- **Simple web app** — a single page presenting the findings with charts;
  keep it static and self-contained.

## Rules

- Every factual claim in an output traces to a source the researcher
  actually read.
- Never let the reporter invent a citation to fill a gap — report the gap.
- Keep API keys out of prompts, logs, and files that get shared.
- Confirm the platform's own setup steps in its README before installing;
  versions and requirements change.
