# Skills Bee 🧠🐝

> A collection of agent-agnostic AI skills — usable by any AI coding agent (Codex, Hermes, Claude Code, Cursor, Copilot, etc.).

Each skill is a standalone markdown document in `SKILL.md` format with a reusable prompt for guiding AI agents on a specific workflow. No runtime dependencies, no code-framework assumptions.

---

## Skills

### [mod-brain](./mod-brain/SKILL.md) — Module-aware code reasoning

**What it does:** Ensures an AI agent reads module-level `MODULE.md` documentation before answering questions, planning changes, or editing code.

**When to use:** Any project organized into modules with self-documenting `MODULE.md` files. Works for backend (Node, Python, Go), frontend (React, Vue), Unity games, monorepos, and flat monoliths.

**Key behavior:**
- Identifies the owning module for a given file or feature request
- Reads the module's `MODULE.md` (purpose, conventions, deps, gotchas)
- Adapts inspection to project type (checks `package.json`, `pyproject.toml`, Unity `Assets/Scripts/`, etc.)
- Respects module boundaries during edits
- Includes a reference template for creating new module docs

---

### [doc-brain](./doc-brain/SKILL.md) — README documentation generator

**What it does:** Creates or updates concise, operation-oriented README docs for services and projects. Focuses on useful context for developers and AI agents — routes, request bodies, consumed services, config, and change rules.

**When to use:** After scaffolding a new service, when an existing README is stale, or when you need a standardized documentation format across a fleet of microservices.

**Key behavior:**
- Reads real code as source of truth (routes, validators, config, models)
- Produces a compact README with tables for routes, dependencies, and source-of-truth files
- Documents environment variables and safe-change rules
- Does not invent routes, bodies, or integrations

---

### [story-brain](./story-brain/SKILL.md) — Lightweight product story writer

**What it does:** Writes, reviews, splits, or refines product stories — clear, one-journey narratives with context, intent, flow, and service involvement.

**When to use:** Before implementing a feature, when reviewing product requirements, or when a conversation needs a structured story format.

**Key behavior:**
- Uses a consistent 6-section shape: Context → Story → Goal → Flow → Services → Checklist
- Prefers concrete named actors over generic placeholders
- Keeps flows in plain language before adding technical detail
- Optional technical checklist for stories touching payments, auth, events, or multi-service flows

---

## Usage

Any AI agent can load a skill by referencing its `SKILL.md` file:

| Agent | How to load |
|---|---|
| **Codex** | Copy the SKILL.md into `~/.codex/skills/<name>/` |
| **Hermes** | `skill_view(name="skill-name")` or copy to skills directory |
| **Claude Code** | Reference via `CLAUDE.md` or project instructions |
| **Cursor** | Reference in `.cursorrules` |
| **Any agent** | Paste the prompt or include in AGENTS.md / README |

## Format

Each skill follows the same structure:

```yaml
---
name: skill-name
description: One-line summary of when to use this skill.
---
```

- **YAML frontmatter** — name + description for agent discovery
- **Required Workflow** — numbered steps the agent should follow
- **Section Guidance** — detailed instructions for each section of the output
- **Edge Cases** — what to do when docs are stale, missing, or contradictory
