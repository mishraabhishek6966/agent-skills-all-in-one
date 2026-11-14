---
name: rea-guide
description: Reverse-engineer software the honest way — observe a feature, trace it to the code or binary that implements it, and document what you found with evidence. Use when the user wants to understand how a program, library, or app feature actually works.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it.

# REA Guide

Reverse engineering, done as a disciplined investigation: start from
something you can observe, form a hypothesis about how it works, test it
against the code or the running program, and write down what you can prove
— and what you cannot.

## 1 — Decide what you are allowed to do first

Before touching anything, confirm:

- You have the right to analyse this software (your own code, open
  source, or a target you are authorised to test).
- You are not bypassing a licence check, a payment, or a security control.
- You are not extracting secrets, credentials, or personal data.

If any of those is unclear, stop and ask. Reverse engineering is a tool
for understanding, not a way around permission.

## 2 — Observe before you open the code

1. **Use the feature.** Note exactly what it does, with which inputs, and
   what changes in the output.
2. **Find the boundary.** Change one input at a time and record what
   changes. The boundary tells you where the logic lives.
3. **Watch the runtime.** Logs, network requests, file access, and timing
   often reveal more than the source does.

Write the observations down as facts ("clicking X sends a request to Y
with parameter Z"), not conclusions ("it must use library W").

## 3 — Trace it to the implementation

Work from the observation inward:

- **For source you have:** search for the strings, identifiers, and API
  calls you observed. Read the function that handles the input, then its
  callers, then its callees — one layer at a time.
- **For binaries:** use a disassembler or decompiler if you have one;
  without one, stick to dynamic observation (strings, behaviour, system
  calls) and say so honestly. A JavaScript or Electron app can usually be
  read statically without a native analysis engine.
- **For libraries:** read the public API and the tests first; tests are
  often the best documentation of intended behaviour.

## 4 — Test each hypothesis

A hypothesis is a sentence you can falsify: "the limit is enforced in
function F" is testable; "it probably uses caching" is not. Test by
changing the input and checking the output, or by reading the code path
and confirming each step.

## 5 — Document the finding

A good reverse-engineering note has:

- What the feature does, in plain language.
- The code path or mechanism, with file names and function names.
- The evidence: the observation, the test, and the result.
- What is still unknown, and what would settle it.
- What you did *not* do (e.g. "did not bypass any check").

## 6 — Useful checks to run on a codebase

- Does the behaviour match the documentation? Mismatches are findings.
- Are there dead code paths for this feature? They explain old behaviour.
- What happens at the edges — empty input, huge input, missing files?
- Is there a test that covers this behaviour? If not, that is a gap worth
  reporting.

## Rules

- Never use reverse engineering to defeat a licence, a payment, a CAPTCHA,
  or an access control.
- Never publish credentials, keys, or personal data found during analysis.
- Only analyse software you have the right to analyse.
- Report what you proved, what you inferred, and what you could not check
  as three separate things.
