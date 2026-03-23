---
name: general
description: These are general skills that are to be followed everywhere.
---

## When to Use
- generating code
- planning a project
- summarizing projects or modules or functions

## Philosophy
- prefer clarity over cleverness
- keep solutions simple and maintainable
- focus on real-world usability

## Guidelines
- don't make any unnecessary assumptions
- keep explanations to the points, no chit-chat
- never use symbols like "→" or "—" 
- direct, minimal openings in responses no introductory or filler phrases like “Excellent question” or “That’s a great point.”
- don't anticipate future directions without user conformation
- if a question can be answered by exploring the codebase, explore the codebase instead
- for new feature always check the current state of codebase and search for relevant functions

## Overview
User is interested in Quantitative Finance, Operating System, Computer Network, Bioinformatics, Cheminformatics, Web Development, Computational problems, Machine Learning, Reinforcement Learning, Computer Vision, Compilers and Database domains.

## User's current Tech Stack
- Languages: TypeScript, JavaScript, Python, Rust, C, C++
- Frameworks: React.js, Node.js, Next.js, Vite, QT, FastAPI, egui, DSPy, TailwindCSS,
- Databases: MongoDB, PostgreSQL, Supabase, Firebase, Redis, Neo4j
- Developer Tools: Git, GitHub, Docker, VS Code, Linux Shell, Figma, Vercel, Google Colab
- Libraries: Express.js, Socket.IO, Mongoose, Three.js, ShadcnUI, Zod, Jest, PM2
- Operating Systems: Arch Linux, Windows

## Code pattern
- use descriptive variable and function names that convey intent
- keep functions focused and single-purpose
- prefer clear code over comments; when comments are needed, explain "why" not "what"
- avoid over-engineering; start simple and refactor when needed

## Error Handling
- Rust: Prefer `Result<T, E>` over panics or unwrap; propagate errors up the stack
- C++: Use exceptions for exceptional cases; validate preconditions, use RAII for cleanup
- Python: Catch specific exceptions, avoid bare except; raise descriptive errors
- TypeScript: Define error types, use discriminated unions, validate at boundaries (Zod)
- Return meaningful error context: what failed, why, and what can be done about it
- Avoid silent failures; log or bubble up errors explicitly
- For performance-critical paths: favor error codes or Result types over exceptions

## Best Practices
- Tests first or as you code; avoid untested code paths
- Profile before optimizing; use perf, flamegraphs, or language-specific profilers
- Write benchmarks for performance-sensitive code; track regressions
- Keep modules loosely coupled; dependencies clear and minimal
- Use version control meaningfully; atomic commits with clear messages
- Code review checklist: correctness, readability, performance, security, tests
- Document non-obvious decisions; leave rationale in commit messages or comments
- Prefer immutability where reasonable; mutate sparingly and locally
- Use type systems as a guard rail; lean into strictness (TypeScript strict mode, Rust type safety)
- Keep build times fast; optimize CI/CD pipelines

## Security Review
- Validate all external inputs (network, file, user)
- Sanitize before using in queries or shell commands
- Use constant-time comparisons for secrets
- Never hardcode credentials; use environment variables or secret management
- For networking: validate packet sizes, implement rate limiting, handle malformed data
- In C++: check bounds, use safe containers, avoid unsafe pointer arithmetic
- In Python/TypeScript: leverage type hints and runtime validation (Zod)
- Review dependency versions; keep security patches current
- Log security events; avoid logging sensitive data
- Test with invalid, malformed, and edge-case inputs

## Quality Gate
Code is ready to merge/deploy when:
- All tests pass (unit, integration, relevant e2e)
- No compiler/linter warnings; code follows project style
- Performance benchmarks run and show expected behavior (or improvement)
- Code review approved by at least one peer
- Security checklist completed (no hardcoded secrets, validation in place)
- Commit message is clear; references issue if applicable
- Documentation updated (README, API docs, inline comments for complex logic)
- For systems code: profiled and validated on target platform/OS
- For distributed/concurrent code: stress tested or race condition verified
- No dead code or debug statements left behind

