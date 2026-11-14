---
name: ai-agent-projects
description: Browse and learn from a large curated collection of AI agent projects and use cases — by framework, by industry, and by pattern — and pick the right example to copy or adapt. Use when the user wants inspiration, a worked example, or a framework comparison before building an agent.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# AI Agent Projects

A map for learning from hundreds of real AI agent projects instead of
starting from a blank page. The collection is organised by framework, by
industry, and by the pattern each project demonstrates. Use it to find a
worked example close to the user's goal, then adapt it — do not copy it
blindly.

## 1 — Browse by what you want to learn

Start from the goal, not from the framework:

| Goal | Look for |
| --- | --- |
| First agent, learn the basics | Single-agent tutorials with one tool |
| Agents that talk to each other | Multi-agent orchestration examples |
| Agents that use tools and memory | RAG, tool-use, and memory patterns |
| Agents in production | Examples with evaluation, logging, and guardrails |
| A specific industry | Healthcare, finance, education, cybersecurity, and more |

## 2 — Compare frameworks before committing

The collection covers the major frameworks (LangGraph, CrewAI, AutoGen,
Agno, and others). Compare them on:

- **Control flow** — explicit graphs vs conversation-based handoffs.
- **Tool use** — how tools are declared and how errors are handled.
- **Memory and state** — what persists between runs, and where it lives.
- **Evaluation** — whether the framework makes it easy to test an agent.
- **Ecosystem** — documentation quality and how actively maintained it is.

Pick the framework whose mental model fits the user's problem, not the
one with the most stars.

## 3 — Study one project properly

For a project close to the user's goal, read:

1. The README — what it does and what it assumes.
2. The agent definition — prompts, tools, and roles in one place.
3. The orchestration — how agents hand work to each other.
4. The failure handling — retries, fallbacks, and what happens when a
   tool fails. This is where most tutorials are thinnest, and where
   production systems live or die.

Write down three things to copy and three things to do differently before
writing any code.

## 4 — Adapt, do not clone

1. Keep the pattern (e.g. planner → researcher → reporter), replace the
   domain.
2. Reduce the tools to the minimum the task needs; every tool is a way
   for the agent to go wrong.
3. Add one evaluation: a fixed input with an expected output, run before
   and after every change.
4. Add logging of tool calls and model outputs from day one; debugging
   an agent without logs is guesswork.

## 5 — Contribute back

If the user builds something worth sharing, the collection accepts
contributions — a clear README, a runnable example, and an honest note
about what is production-ready and what is a demo.

## Rules

- Treat every example as a starting point, not a production system:
  check its dependencies, its handling of secrets, and its error paths
  before using it for real work.
- Never copy credentials or API keys from an example project.
- Credit the original project when adapting its design.
