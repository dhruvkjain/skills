---
name: refactor
description: Instructions for refactoring code.
---

## When to Use
- user mentions "refactor" or "improve architecture"

## Guidelines
- Never refactor while RED. Get to GREEN first.
- You can't test everything. Confirm with the user exactly which behaviors matter most.

## Overview
Look for 
- Duplication: Extract function/class
- Long methods: Break into private helpers (keep tests on public interface)
- Shallow modules: Combine or deepen
- Feature envy: Move logic to where data lives
- Primitive obsession: Introduce value objects
- what new code reveals about existing code
- apply SOLID principles where natural

