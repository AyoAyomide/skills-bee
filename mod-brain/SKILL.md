---
name: mod-brain
description: Workflow for repositories that use module-level MODULE.md files to document module purpose, conventions, dependencies, tags, implementation notes, and issue guidance. Use when answering questions, planning changes, reviewing code, or editing files in any project that contains MODULE.md files. Works for any project type — backend, frontend, Unity game, monorepo, or flat monolith.
---

# Mod Brain

## Overview

Respect module-local documentation before reasoning about or changing a codebase. Treat each module's `MODULE.md` as the first source of truth for that module's purpose, workflow, conventions, and traps.

This skill is **project-agnostic** — works for any tech stack and project layout (Node, Python, React, Unity, flat monolith, monorepo). It does not assume any specific language, build system, or framework.

## Required Workflow

### 1. Detect whether the repository contains module docs

Search for MODULE.md files. Look in the project root and recursively in subdirectories:

| Method | Command |
|--------|---------|
| ripgrep (fast) | `rg --files \| rg '(^\|/)(MODULE\|MOD\|Mod)\.md$'` |
| find (fallback) | `find . -maxdepth 5 -type f \( -name "MODULE.md" -o -name "MOD.md" -o -name "Mod.md" \) 2>/dev/null` |
| generic | Search file tree for any file named `MODULE.md`, `MOD.md`, or `Mod.md` |

If no module docs exist, continue with normal project inspection.

### 2. Identify the owning module before answering or editing

- **For a file path:** walk up the directory tree to find the nearest ancestor containing a `MODULE.md` (also checks `MOD.md`, `Mod.md` for backward compatibility).
- **For a feature request:** map the feature terms to likely module folders, then read the matching module doc.
- **If multiple modules are involved** (e.g. "add a login button that calls the auth API"), read each relevant module doc — frontend module + backend module.
- **In Unity projects:** Modules often sit under `Assets/Scripts/` or `Assets/` subfolders. Walk up through `Assets/` as needed.

### 3. Read the module doc before giving implementation advice

Look for these sections in the MODULE.md:

| Section | What to find |
|---|---|
| Purpose | What this module does and its boundaries |
| Key Files | Entry points, important source files |
| Conventions | Naming, patterns, events, data flow |
| Dependencies | Internal and external dependencies |
| Tags | Keywords for module categorization and search |
| Notes | Gotchas, known issues, design rationale |
| Issue Guidance | How to triage issues in this module |

### 4. Adapt per project type

The module doc tells you the *conventions* — adapt your inspection style to the project type:

| Project Type | What to check after reading the module doc |
|---|---|
| **Backend** (Node, Python, Go, etc.) | Check `package.json`, `pyproject.toml`, `go.mod` in the module root. Inspect API routes, DB schemas, service classes. |
| **Frontend** (React, Vue, etc.) | Check components, pages, routing, state management, API client files. Look for component tree structure. |
| **Unity game** | Check `Assets/Scripts/`, look for MonoBehaviours, ScriptableObjects, Prefabs in the module's folder. Inspect scene references, asset dependencies. |

### 5. Use the module doc to guide the response

- Lead with module-level instructions when they answer the user directly.
- Then inspect code, assets, prefabs, tests, or docs as needed.
- Do not contradict the module doc without verifying current code and explaining the mismatch.

### 6. When editing code

- Keep changes within the owning module unless the module doc or active references require cross-module work.
- Follow the module's naming, folder, event, and dependency conventions.
- If the module doc is stale, update it only when the user asks or when the code change would otherwise leave misleading instructions.

## Handling Different Project Layouts

### Flat monolith (single src/ directory)

If the whole project is a single folder with no nested module directories, one root `MODULE.md` at the project root is sufficient. The skill still applies — it just reads the single file.

### Monorepo (multiple apps/packages)

For monorepos with e.g. `apps/web`, `apps/api`, `packages/shared` — each app/package is a module. Place a `MODULE.md` at each app's root. The skill treats each independently.

### Unity project

Unity projects use `Assets/Scripts/` as the script root. Typical module layout:

```
MyGame/
├── Assets/
│   ├── Scripts/
│   │   ├── Combat/
│   │   │   ├── MODULE.md
│   │   │   ├── CombatManager.cs
│   │   │   └── DamageSystem.cs
│   │   ├── UI/
│   │   │   ├── MODULE.md
│   │   │   └── ...
│   │   └── MODULE.md  ← optional: top-level script module doc
│   ├── Prefabs/       ← store MODULE.md here for prefab-related patterns
│   └── ...
├── Packages/
└── MODULE.md  ← optional: project overview
```

When reading a Unity module doc, also look for:
- **Prefab references** — which prefabs are managed by this module
- **ScriptableObject configs** — asset-based configuration files
- **Scene dependencies** — which scenes need this module loaded

## Response Habit

When a user asks "how do I..." for a module-backed feature, first answer from the module doc if it contains an explicit note. Then add exact files or implementation details from code inspection.

Example:

```
I checked the module note first. The module's MODULE.md says this flow is controlled from the UI action. The backing data lives in ...
```

## Edge Cases

- If the user asks about the whole project, read the root README/agent docs first, then relevant module docs.
- If the user references an open file, read that file's owning module doc even if the user does not mention the module by name.
- If a module doc has only tags or sparse notes, still use it as a signal, then inspect nearby code to fill in details.
- If docs and code disagree, say so briefly and base implementation on verified active code.

## MODULE.md Reference Template

Use this template when creating a new module doc:

```markdown
---
name: module-name
description: "One-line summary of what this module does"
tags: [keyword1, keyword2, keyword3]
type: backend | frontend | unity | shared
---

# Module Name

## Purpose
What this module owns and its boundaries. What goes here vs what belongs elsewhere.

## Key Files
- `src/main.ts` — entry point, orchestration
- `src/services/ServiceName.ts` — business logic
- `src/types/types.ts` — type definitions

## Conventions
- Naming: PascalCase for classes, camelCase for instances
- Data flow: unidirectional via EventBus
- Error handling: custom error classes, never throw raw strings

## Dependencies
- `@org/shared-lib` — shared utilities
- Internal: depends on `AuthModule` for user context

## Notes
- Known limitation: X doesn't handle concurrent writes yet
- Design decision: Y was chosen over Z for performance reasons

## Issue Guidance
- Performance issues in combat system → check `CombatManager.Tick()`
- Data loss bugs → check serialization in `SaveSystem.cs`
```
