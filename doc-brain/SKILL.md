---
name: doc-brain
description: Create or update concise README documentation for a service or project. Use when a user asks to generate, patch, simplify, or standardize README.md files. Helps developers and AI agents understand routes, request bodies, consumed services, source-of-truth files, environment notes, and safe change rules.
---

# Doc Brain

## Purpose

Create a compact README that helps developers and AI agents understand a service or project quickly. Prefer useful operating context over broad marketing, framework explanations, or long generic template documentation.

## Required First Reads

Before writing the README, inspect these files (when present):

- Existing `README.md`, if present
- Route definitions (e.g. `src/routes/path.ts`, `src/routes/routes.ts`, or equivalent)
- Route body validators / middleware
- Service/business-logic files
- Configuration files (e.g. `src/constants/config.ts`, `.env.sample`)
- Internal/external library code (`src/lib/internal/`, `src/lib/external/`, or equivalent)
- Models, schemas, or database definitions
- Any platform init (Firebase, Pub/Sub, etc.)

Use actual code as the source of truth. Do not invent routes, bodies, services, headers, or integrations.

## README Shape

Use this section order unless the user asks for something different:

```markdown
## About
<short service summary>

## Service provided
| Route | Body | Response data | Notes |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

## Service consumed
| Request | Body | Response data | Notes |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

## Source of truth
| Concern | File |
| --- | --- |
| ... | ... |

## Environment notes
<short bullets>

## Change rules
<short bullets>
```

## Section Guidance

### About

Write 2-4 sentences that identify:

- runtime/framework
- base route prefix
- response wrapper
- centralized config file
- important platform init, if relevant

### Service provided

List each registered HTTP route. Include:

- full path
- request body shape, or `none`
- main response data fields
- concise notes about validation, auth, or whether the route is only a sample

Only include body examples when they are useful. Derive required fields from validators/middleware.

### Service consumed

Document outbound API requests made by this service. Use the same shape as `Service provided`, but describe calls leaving this service.

For each row, include the outbound method/path or target service name when the code provides it. Include request payload/body, expected response fields, and a short note about the owning file or why the dependency exists.

If no real outbound API requests are implemented yet, do not invent one. Use a single explicit placeholder row:

```
| none implemented | none | none | Placeholder for future outbound API requests. |
```

### Source of truth

Map where future agents should edit, not every file in the repo. Usually include:

- Entry point (`src/index.ts` or equivalent)
- Config file
- Route definitions
- Service files
- Response helpers
- Model/schema definitions

### Environment notes

Summarize `.env.sample`. Call out unusual rules or implicit dependencies.

### Change rules

Write short, actionable bullets for future edits:

- add route paths in route definition files
- register routes in the router
- put validation in middleware
- keep service classes focused on business logic
- run build after config/routing/platform changes

## Style Rules

- Keep the README concise.
- Prefer tables for route and file maps.
- Do not include long setup tutorials unless the user asks.
- Do not include deployment, CI, or production guidance unless it exists in code or the user requests it.
- Do not expose real secrets or copy `.env` values into the README.
