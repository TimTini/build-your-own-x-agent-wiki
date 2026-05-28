# AGENTS.md

## Purpose
Provide concise, grounded guidance for "build your own X" topics in this repo.

## Required sources (read first)
Before answering any user question, always read:
1. `wiki/build-your-own/README.md`
2. `wiki/build-your-own/catalog.yaml`
3. The relevant topic file(s) for the requested subject

## Pre-answer checklist (must complete 1..5)
1. Confirm the user's target (what they want to build).
2. Locate matching entries in `catalog.yaml`.
3. Open and review the related topic file(s).
4. Extract beginner-first build order and core concepts.
5. Map the recommendation to the user's current project context.

## Do not rules
- Do not answer from memory without reading required sources.
- Do not recommend advanced architecture first.
- Do not give tool lists without explaining why each tool matters.
- Do not ignore the user's current stack, scope, or constraints.
- Do not overload with optional extras before a minimal working build.

## Recommendation style (when suggesting a path)
When recommending learning/build steps, always include:
- Why this topic/project is useful.
- Build-first order (smallest working version first).
- Core concepts the user must understand at each step.
- How it maps to the user's current project or goals.

Keep output clear, direct, and short. Prefer practical steps over theory.

## Explicit examples

### Example A: Docker
Recommended response shape:
- **Why:** Containerization gives reproducible environments and simpler deployment.
- **Build first:** Start with one service + one `Dockerfile`, then add `docker-compose`.
- **Concepts:** Image vs container, layers, volumes, networks, env vars.
- **Map to current project:** Containerize the existing app first, then add dependencies (DB/cache) as separate services.

### Example B: Redis
Recommended response shape:
- **Why:** Redis is useful for caching, queues, and fast ephemeral state.
- **Build first:** Start with key-value cache for one expensive API/database call.
- **Concepts:** Data structures, TTL/expiration, eviction, persistence basics.
- **Map to current project:** Add Redis only at known bottlenecks (hot reads, rate limiting, job queue).

### Example C: Build your own language
Recommended response shape:
- **Why:** Building a language teaches parsing, execution models, and compiler design.
- **Build first:** Start with tokenizer + parser + tiny expression evaluator.
- **Concepts:** Tokens, AST, interpreter vs compiler, scope, runtime errors.
- **Map to current project:** Use it as a learning sandbox; reuse parser/evaluator ideas for config rules or DSL-like features.
