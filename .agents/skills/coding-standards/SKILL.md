---
name: coding-standards
description: "Apply shared code quality rules when writing or reviewing code."
license: MIT
metadata:
  version: "1.0"
---

# Coding standards

Use [`coding-principles`](../../rules/coding.md#coding-principles), [`simplicity`](../../rules/coding.md#kiss-yagni-and-scope), [`comments`](../../rules/coding.md#disciplined-comments) and [`type-safety`](../../rules/coding.md#type-safety) as the source of truth. Open only sections relevant to the task.

Before changing code, check nearby implementations and project conventions. Reuse existing types, components and tools where suitable; run available format, lint, type and test commands for the changed scope. Do not install dependencies just to check.

## Reuse and design

- Look for an existing resource/config with the same purpose before creating one.
- Use interfaces and dependency injection only when real substitution is needed; use composition unless inheritance models a stable `is-a` relationship.

## Comments

- Default to no comments. Add one only when code and names cannot clearly express a non-obvious reason, constraint, invariant or workaround.
- Do not narrate behavior, restate signatures or explain straightforward logic; prefer clearer names or simpler code. Add `@param`/`@return` only when needed information is missing from the signature.
- Never leave commented-out code, context-free TODOs, banners or stale comments. Keep necessary comments short and update or remove them when code changes.

## TypeScript

- Never use `any`, implicit `any`, `as unknown as T`, `@ts-ignore` or lint suppression to bypass types. Validate `unknown` at boundaries.
- Reuse or derive domain/SDK/schema types; create types only for distinct concepts and group them by domain. Use `import type` where appropriate.
- Run the existing type checker/linter and fix errors at the source; never use assertions to hide unverified data.
