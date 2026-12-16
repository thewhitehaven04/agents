---
name: Planning
description: Plan feature implementation using existing patterns, research, and structured tradeoff analysis
slash: true
---

# Planning

For high-level feature requirements. Keep it tight; avoid needless round trips.

## 1. Research

In parallel, before writing anything:
- Docs, `AGENTS.md`, ADRs, conventions.
- Codebase for similar features and reusable patterns/hooks/services.

## 2. Propose

Give a short set of viable approaches. For each: name, how it works at high level, and **tradeoffs** (complexity, maintainability, performance, consistency, testing, extensibility). If an existing pattern is a clear fit, lead with reusing it.

## 3. Ask once

One batch of questions covering only what's genuinely uncertain (scope, edge cases, integration, approach choice). Ask about documenting the pattern only if you reused one; otherwise skip.

Do not guess when requirements are ambiguous. Stop after the user answers.