---
name: astryx-guide
description: Build interfaces with a customisable, agent-friendly React design system — themeable components, design tokens, and a sandbox for trying ideas. Use when the user wants a consistent UI kit for a React app or wants agents to build UI from a shared system.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# Astryx Guide

A practical guide to building with a modern React design system: a
component library, a theming layer built on design tokens, and tooling that
lets people and AI agents build screens from the same source of truth.

## 1 — What the system gives you

- **Components** — the usual set (buttons, inputs, dialogs, tables, cards,
  navigation) with accessible behaviour built in, not bolted on.
- **Design tokens** — colour, spacing, type, and radius defined once as
  tokens, so a theme change is a token change, not a hundred edits.
- **Theming** — light and dark modes plus brand themes from the same token
  set.
- **Sandbox and Storybook** — a live playground for trying components and
  a catalogue that documents every variant.
- **Agent-friendly structure** — components and tokens are described in a
  machine-readable way, so an AI agent can pick the right component and
  use it correctly instead of inventing one-off styles.

## 2 — Start a project with it

1. Install the core package and its peer dependencies (React 19+).
2. Wrap the app in the theme provider and load the default theme.
3. Build the first screen using only system components — no custom CSS
   for spacing, colour, or type.
4. Open the sandbox, try the screen's variants, and fix what looks wrong
   there, not in the app code.

## 3 — Working rules

- **Tokens before values.** Never write a raw hex colour, pixel size, or
  font stack in a component. If the token does not exist, add the token.
- **Components before custom.** If a pattern repeats twice, it is a
  candidate for a shared component; if it repeats three times, it must be
  one.
- **Variants, not overrides.** Need a different-looking button? Add a
  variant to the system. Do not override styles at the call site — that
  is how a design system quietly dies.
- **Accessibility is a requirement.** Every interactive component must be
  keyboard-operable and labelled; check with a keyboard, not just a mouse.

## 4 — Theming for a brand

1. Copy the default token set and change the brand tokens (primary colour,
   surface, type scale).
2. Check contrast ratios for text on every surface you changed.
3. Preview light and dark modes side by side before shipping the theme.

## 5 — Agents building UI

When an agent builds screens with this system, give it:

- The component catalogue (names, props, and when to use each).
- The token list, with a rule: tokens only, no raw values.
- One example screen built the right way, to copy the structure from.

Review the agent's output in the sandbox before merging — the fastest
way to catch a wrong component choice.

## Rules

- Check the project's current docs and version before installing; the
  system is in beta and APIs can change.
- Do not fork the system to add one screen's styling — extend it through
  tokens and variants.
- Keep the system as a dependency, not a copy-paste, so updates flow in.
