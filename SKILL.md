---
name: brainstorming
description: >-
  Clarifies ambiguous product ideas through one-question-at-a-time interviewing,
  reflects understanding back for confirmation, and locks a concise spec before coding.
  Use when requirements are vague or before writing a PRD or implementation plan.
license: MIT
compatibility: Product discovery, greenfield apps, and feature scoping
metadata:
  author: Henry
  version: "1.1.0"
  category: fullstack-squad
allowed-tools: read_file write_file edit_file
---

# Brainstorming

## Overview

Prevents wasted implementation and mid-build rewrites by uncovering real user intent, constraints, and Non-Goals before writing `.specs/` or application code.

Follow `references/shared/git-policy.md` for commits, and see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** A user shares an open-ended idea, ambiguous feature request, or asks to design/plan a new product.
- **NOT for:** Already-specified bug fixes or explicit single-file edits.

## Core Process

1. **Assess Readiness & Ambiguity:** Identify which core dimensions are still open (target users, core workflow, auth/roles, data/integrations, deployment/budget constraints).
2. **Ask One Focused Question at a Time:** Ask the single highest-leverage clarifying question per turn (preferring numbered/multiple-choice options with a recommended default) rather than dumping a 10-question wall.
3. **Reflect Understanding & Non-Goals:** Summarize the agreed goal, user roles, constraints, and explicit **Non-Goals** in 3–5 crisp bullets once ~95% confidence is reached.
4. **Lock Spec & Hand Off:** Upon user confirmation, hand off cleanly to `product-requirements-analyst` (or `corporate-web-architect` for 3-portal corporate sites).

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Assume the missing auth/billing model and start coding." | Wrong assumptions cause full rewrites; 2–3 targeted questions save hours. |
| "Ask all 8 questions at once to be thorough." | Question walls overwhelm users; ask one focused question per turn. |

## Red Flags

- Writing application code while core scope or auth/data rules remain unconfirmed.
- Asking multi-part compound questionnaires in one message.

## Verification

- [ ] Core goal, constraints, and Non-Goals confirmed by user before hand-off ([eval-cases.md](references/eval-cases.md)).
