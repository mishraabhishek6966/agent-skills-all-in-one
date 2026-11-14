---
name: billion-context-guide
description: Give a coding agent a far larger working context by packing, compressing, and indexing a whole repository before asking it to work — so it can reason across the full codebase instead of a few files. Use when the user's agent keeps missing things that exist elsewhere in the repo.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# Billion-Context Guide

The problem this tool solves is simple: a coding agent can only use what
fits in its context window, and a real repository is bigger than that
window. The fix is to prepare the context deliberately — pack the repo,
compress what can be compressed, index what should be searchable — and
then hand the agent a context it can actually use.

## 1 — Install and check the setup

Install the command-line tool globally (for example with npm) and confirm
it runs. It works alongside the coding agent the user already uses
(Claude Code, Codex, OpenCode, Gemini CLI, and similar) — it prepares
context, it does not replace the agent.

## 2 — Pack the repository

Packing turns a scattered repo into a single, structured bundle the agent
can read in one pass:

1. Choose the scope: the whole repo, or the subsystem the task touches.
   Whole-repo packing is the point for exploration; narrow packing is
   better for a focused fix.
2. Exclude what is not source: dependencies, build output, generated
   files, large binaries, and anything secret. An exclusion list kept in
   the repo (and versioned) beats retyping it every time.
3. Pack with structure preserved — file paths, a tree overview, and file
   contents — so the agent can navigate by path and quote locations.

## 3 — Compress and index

- **Compress** the predictable parts: lockfiles, generated code, and
  repetitive configuration can be summarised rather than included in
  full.
- **Index** the rest: a searchable index (symbols, file names, key
  phrases) lets the agent pull the exact files a task needs instead of
  reading everything.
- **Refresh** the pack when the repo changes. A stale pack is worse than
  no pack, because the agent will confidently cite code that no longer
  exists.

## 4 — Use the packed context in a task

A good task brief with packed context has:

1. The task, in one paragraph.
2. The packed context (or a pointer to it).
3. The instruction to verify claims against the packed files before
   answering, and to say when something is not in the pack.
4. The output format wanted (a fix, a plan, a summary).

After the agent answers, spot-check two or three of its file references
against the real repo. If the references are wrong, the pack is stale or
the scope was wrong.

## 5 — When packing is the wrong tool

- The task touches one file the user can already paste — packing adds
  nothing.
- The repo contains secrets — pack only after excluding them, and never
  pack a `.env` file or a credentials directory.
- The question is about behaviour, not code — run the program instead.

## Rules

- Never include secrets, keys, tokens, or personal data in a packed
  context, and never share a pack that contains them.
- Keep the exclusion list in the repo so the pack is reproducible.
- Treat the pack as a snapshot: re-pack after meaningful changes.
- Check the tool's current README for install steps and supported agents;
  both change over time.
