---
name: suparagent-guide
description: Set up and use a workspace of named AI coworkers — each with a job, a workspace, memory, routines, and approval rules — to get real multi-step work done. Use when the user wants persistent agents that work on their behalf instead of one-off chat answers.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# Suparagent Guide

A workspace where AI agents are coworkers, not chatbots: each agent has a
name, a job, a workspace of its own, memory of past work, routines it runs
on a schedule, and rules about what it may do without asking.

## 1 — Design the team before creating it

For each agent, write down:

- **Name and job** — one job per agent ("Weekly Briefing Agent", not
  "General Helper").
- **Workspace** — which folders and files it may read and write. Narrow
  beats broad: an agent with the whole drive is an agent that will
  eventually touch the wrong file.
- **Memory** — what it should remember across sessions (preferences,
  project facts, past decisions) and what it must never store (secrets,
  personal data it does not need).
- **Tools** — which tools it may use (web search, file editing, running
  commands, sending messages).
- **Approval rules** — what it may do alone (draft, research, organise)
  and what needs the user's approval first (send, publish, delete,
  spend money).

Save this as the agent's charter in its workspace. If the charter is
vague, the agent's behaviour will be vague.

## 2 — Ways to run it

- **Desktop app** — the simplest start; install and create agents locally.
- **Self-hosted server** — for a team or for always-on routines; follow
  the project's self-hosting guide and keep it behind authentication.
- **Hosted service** — the vendor's cloud version; a separate product with
  its own pricing. Do not assume self-hosted and hosted behave identically.

Bring your own model provider account in every case — the workspace does
not include a model subscription.

## 3 — A first useful agent: the weekly briefing

A good first agent, because it exercises memory, tools, and approvals:

1. Every Friday, collect: project updates from the workspace, calendar
   events for next week, and open tasks.
2. Draft a briefing (done, next, blocked) and save it as a draft.
3. Ask the user to approve before sending it anywhere.

Run it for three weeks before adding a second agent. One working agent
teaches you more than five half-configured ones.

## 4 — Routines and memory

- **Routines** are scheduled tasks with a fixed brief ("every Monday 9am,
  summarise new inbox items"). Give each routine a written brief and a
  place to save its output.
- **Memory** should be curated: the agent writes down decisions and facts,
  and the user can correct or delete them. Review memory monthly; stale
  memory causes confident mistakes.
- **Conversations** stay in the workspace so work can be resumed, quoted,
  and audited later.

## 5 — Safety rules that do not bend

- The agent never sends, publishes, deletes, or spends without approval
  unless the user explicitly allowed that exact action.
- The agent never asks for, stores, or repeats credentials.
- The agent's workspace is the boundary: it does not reach outside it.
- Every consequential action is logged where the user can see it.

## Rules

- This is an actively developed project — check the current docs and known
  limitations before relying on it for important work.
- Do not grant an agent access to files or accounts it does not need for
  its one job.
- Review approvals promptly; a queue of stale approvals teaches the user
  to approve blindly, which defeats the purpose.
