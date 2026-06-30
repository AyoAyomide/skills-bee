---
name: story-brain
description: Use this skill when creating, updating, reviewing, splitting, or refining lightweight product story files that explain context, user intent, goals, flows, service involvement, and optional technical notes.
---

# Story Brain

Use this skill to keep product stories clear, lightweight, and useful for product thinking before implementation.

## Default Shape

Use the project story template in `Stories/template.md` when available. If a project has its own story template, preserve its structure unless the user asks to change it.

Keep stories in this order:

1. Context
2. Story
3. Goal
4. Flow
5. Services Involved
6. Optional Technical Checklist

## Writing Rules

- Prefer concrete actors like `UserX`, `CustomerX`, `StudioX`, `GameX`, `ProductX`, an admin, or a named service.
- Use one precise reference for each story subject. Choose one single noun.
- Avoid slash-paired labels. Write one exact label instead of asking the reader to choose between alternatives.
- Keep the story focused on one journey.
- Write the flow in plain steps before making it technical.
- Avoid turning every story into a full engineering spec.
- Do not add open questions by default.
- Use the optional checklist only when the story touches payments, wallets, consent, auth, events, external integrations, or multiple services.

## Section Guidance

### Context

Describe the setup before the story starts:

- Subject
- Actor state
- Starting point

### Story

Use:

```md
As a [specific actor],
I want to [complete a capability],
so that [clear outcome].
```

### Goal

Capture what matters:

- Main goal
- Success looks like
- Things to avoid

### Flow

Write the path as numbered steps. Include key user actions, redirects, service checks, and visible outcomes.

### Services Involved

List only services that actually participate in the story.

### Optional Technical Checklist

Only fill this when relevant:

- Events
- Data Contracts
- JWT Claims
- Consent Security
- Wallet Impact
- Observability
- Notes

## Review Heuristics

When reviewing a story, check:

- The actor and starting state are clear.
- The flow has a beginning, middle, and end.
- The goal explains what success means.
- Service names match the project architecture.
- Technical details are present only when they reduce ambiguity.
