# Build-Your-Own Wiki (Agent Guide)

## What this wiki is
This folder is an agent-facing project picker built from curated "build your own X" resources.  
Use it to quickly map user intent to a practical tutorial/resource with clear scope, milestone, and warnings.

Primary data source:
- `catalog.yaml` (normalized resource catalog)

## How future agents should use it
1. Read `catalog.yaml`, not raw source lists, for project selection.
2. Filter by user constraints first: goal, preferred language, difficulty, and timeline.
3. Pick 1-3 candidate resources; explain trade-offs in plain terms.
4. Propose a tiny first milestone from `first_milestone`, then expand only if user confirms.
5. Treat every resource as learning material, not production architecture.

## Main categories (practical dimensions)
The `category` field currently has limited signal (often `other`). For reliable matching, use:
- `technology`: domain/topic family (database, web server, compiler, OS, etc.)
- `language`: implementation language preference
- `difficulty`: `beginner` / `intermediate` / `advanced` / `unknown`
- `concepts`: core ideas to learn
- `use_when`: intent hints for when this resource fits

## How to choose a project by user intent
Use this decision order:
1. **Intent**: what they want to learn/build now (e.g., "learn networking", "build toy DB").
2. **Constraint**: language, timebox, and skill level.
3. **Scope fit**: pick resources with a small, testable `first_milestone`.
4. **Risk check**: avoid broad projects if user asks for quick wins.
5. **Output**: recommend one primary choice + one fallback.

Quick intent examples:
- "I want systems fundamentals" -> prioritize OS, networking, database technologies.
- "I want portfolio-friendly visual output" -> prioritize graphics/game/rendering tracks.
- "I want AI hands-on" -> prioritize LLM/RAG/neural-network tracks with small datasets first.

## How to add a new resource
1. Add a new item directly under `resources:` in `catalog.yaml`.
2. Fill all required fields: `id`, `title`, `technology`, `language`, `difficulty`, `source_url`, `concepts`, `project_idea`, `first_milestone`, `notes`, `use_when`.
3. Keep values practical and short (`use_when`, `project_idea`, `first_milestone`, `notes`).
4. Validate:
   - YAML is parseable
   - `id` is lowercase kebab-case and unique
   - `source_url` is a non-empty `http/https` link

## How to use `catalog.yaml`
Treat each `resources[]` item as one recommendation unit:
- `id`: stable reference key for chat history/tooling
- `title`, `source_url`: what to show user
- `technology`, `language`, `difficulty`: hard filters
- `use_when`, `concepts`: semantic matching to intent
- `project_idea`, `first_milestone`: immediate execution plan
- `notes`: caveats/scope guardrails

Minimal agent workflow:
1. Filter by language + difficulty.
2. Rank by overlap between user goal and `use_when`/`concepts`.
3. Return top picks with milestone-first recommendation.

## Safety warning (must follow)
Do **not** copy tutorial code blindly into user projects.
- Re-implement core ideas in the user's codebase style and constraints.
- Validate licensing, dependency safety, and API/runtime compatibility.
- Add tests around adapted logic before merging.
- Call out security/performance assumptions from tutorial code explicitly.
