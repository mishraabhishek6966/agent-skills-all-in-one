---
name: topcoat-guide
description: Build full-stack Rust apps with a batteries-included framework — server, client, and shared code in one project — and follow its conventions for agents (skills, commits, prose, and style). Use when the user wants to start or work in a Topcoat project.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# Topcoat Guide

A guide to building full-stack Rust applications with Topcoat: one
project, shared code between server and client, and strong conventions —
including agent-oriented skills for checks, commits, and writing — that
keep the codebase consistent.

## 1 — What Topcoat is

A modular, batteries-included Rust framework for full-stack apps. The
pitch is simplicity and productivity: routing, data, rendering, and
deployment conventions come with the framework instead of being assembled
from a dozen crates. Read the project's `llms.txt` first when working as
an agent — it is the authoritative summary of the framework's APIs and
application conventions.

## 2 — Start a project

1. Create the project from the template or starter, and confirm it builds
   and serves the default page.
2. Learn the layout: where server code, client code, and shared code live,
   and which files are generated.
3. Make one small change end to end (a new route with a new piece of
   data) before building the real feature. If the small change is hard,
   the mental model is wrong — re-read the docs rather than pushing on.

## 3 — Conventions to follow

- **Shared types first.** Define the data shape once, in shared code, so
  the server and client cannot drift apart.
- **Server for data, client for interaction.** Keep business rules and
  data access on the server; the client renders and handles input.
- **Follow the bundled skills.** The project ships agent skills for
  running checks, writing commits, writing prose, keeping style
  consistent, and working with macros and pull requests. Use them instead
  of inventing a local workflow — they encode the maintainers' standards.
- **Small commits, clear messages.** The commit skill's conventions exist
  so history stays readable; follow them even for local work.

## 4 — Checks before shipping

Run the project's check skill (or its underlying commands) before every
commit: format, lint, tests, and build. A full-stack change that passes
on the client but fails on the server is not done.

## 5 — When something breaks

- A type error across the client/server boundary usually means the shared
  type changed on one side only — rebuild both.
- A macro error is usually a usage error — read the macro skill's
  examples before rewriting the macro.
- If the framework's behaviour surprises you, check `llms.txt` and the
  docs before assuming a bug; the framework is young and its conventions
  are deliberate.

## Rules

- Follow the project's own skills and style guides; they are part of the
  codebase, not suggestions.
- Do not add a dependency for something the framework already provides.
- Check the current docs and `llms.txt` for the version in use — APIs
  change between releases.
- Keep secrets (database URLs, keys) in environment variables, never in
  code.
