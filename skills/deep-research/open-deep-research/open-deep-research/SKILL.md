---
name: open-deep-research
description: Run a deep research job in the open: plan the question, search and extract from live sources, synthesise with citations, and save the report. Use when a single search is not enough and the answer must be traceable to sources.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# Open Deep Research

A research method built from three public ingredients: a web search and
extraction service, a reasoning-capable language model, and a report the
reader can check. No fine-tuned research model is required — the discipline
is in the process, not the model.

## 1 — Frame the question before searching

Write down, in `research/brief.md`:

- The question in one sentence, and what a good answer would let the user
  decide or do.
- Scope: what counts as in scope, and what is explicitly out of scope.
- Depth: quick scan (a handful of sources), standard (a dozen sources
  across viewpoints), or deep (dozens of sources, primary documents).
- What would change the answer — the key uncertainties to resolve.

If the question is vague ("research AI in healthcare"), narrow it with the
user first: a vague brief produces a vague report.

## 2 — Search in rounds, not in one blast

1. **Round 1 — landscape.** Broad searches for the main terms. Collect
   the 5–10 most relevant results and note what sub-questions they raise.
2. **Round 2 — depth.** Search the sub-questions, plus primary sources
   (official docs, papers, filings, standards) rather than summaries of
   summaries.
3. **Round 3 — challenge.** Search for the counter-position: criticism,
   limitations, failed attempts, dissenting data. A report with no
   counter-evidence is a brochure.

For each round, record the query used and the sources returned. Queries
are part of the method — someone should be able to re-run them.

## 3 — Extract, do not skim

For each source worth keeping, extract:

- The claim(s) it supports, in your own words.
- The exact numbers, dates, and names — copied carefully, not paraphrased
  from memory.
- The source's own limits (sample size, date, geography, funding).
- A link and an access date.

Discard sources that only repeat another source. Prefer the original.

## 4 — Synthesise with citations

Structure the report:

1. **Answer first** — the direct answer in a paragraph, then the detail.
2. **Evidence** — findings grouped by sub-question, each with citations.
3. **Disagreements** — where sources conflict, say so and show both sides.
4. **What is still unknown** — questions the sources did not settle.
5. **Sources** — every source, with a link.

Rules for the report:

- Every factual claim carries a citation. No citation, no claim.
- Numbers keep their units, dates, and scope ("US, 2024, adults 18+").
- Do not smooth over a disagreement to make the report read better.
- Mark anything inferred as inference, not fact.

## 5 — Save and share

Save the brief, the query log, the extracted notes, and the final report
under `research/<topic>/`. The report should be readable without the
notes, and the notes should let anyone re-run the research.

## Rules

- Never invent a citation, a statistic, or a source. A missing source is
  reported as missing.
- Prefer primary sources; treat secondary summaries as leads, not proof.
- Respect paywalls and robots rules — use public summaries or the source's
  own abstract when the full text is not accessible, and say so.
- Keep API keys (search service, model provider) in environment variables.
