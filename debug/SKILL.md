---
name: debug
description: Systematic debugging methodology and language-specific debugging commands.
---

## When to Use
- user mentions "debug" or "whats wrong here"

## Guidelines
- check if functions are present for operating system and in the programming language that user wants
- careful control over allocations, contention, and tail latency

## Overview


## 7 step protocol
1. Reproduce: Get it to fail consistently. Document exact steps, inputs, and environment.
2. Isolate: Narrow scope. Comment out code, use binary search, check recent commits with git bisect (if possible).
3. Hypothesize: Form a specific, testable theory about the root cause.
4. Instrument: Add targeted logging, breakpoints, or assertions.
5. Verify: Confirm root cause. If hypothesis was wrong, return to step 3.
6. Fix: Suggest a minimal correct fix. Resist the urge to refactor while debugging.
7. Regression Test: Write a test that catches this bug. Verify it passes.

## Common Error Patterns

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `Cannot read property of undefined` | Missing null check or wrong data shape | Add optional chaining (`?.`) or validate data |
| `ENOENT` | File/directory doesn't exist | Check path, create directory |
| `CORS error` | Backend missing CORS headers | Add CORS middleware with correct origins |
| `Module not found` | Missing dependency or wrong import path | `npm install`, check config paths |
| `Hydration mismatch` (React) | Server/client render different HTML | Ensure consistent rendering, use `useEffect` for client-only |
| `Segmentation fault` | Memory corruption, null pointer | Check array bounds, pointer validity |
| `Connection refused` | Service not running on expected port | Check if service is up, verify port/host |
| `Permission denied` | File/network permission issue | Check chmod, firewall, sudo |

