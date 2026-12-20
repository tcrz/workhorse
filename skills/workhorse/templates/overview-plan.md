---
status: draft
generatedAt: {{GENERATED_AT}}
request: {{REQUEST_ONE_LINER}}
featureCount: 0
assumptions: []
featureTypes: {}
---

# Overall plan

_Phase 1 of the planning subagent — see AGENTS.md **Planning Phase**. This document is the source of truth for the whole request. Phase 2 sub-plans (per item) live at `.harness/plans/feat-NNN.md` (features) or `.harness/plans/bug-NNN.md` (bug fixes) and link back here._

_This plan always covers the full request; implementation order is decided after Phase 2 breakdown approval (see AGENTS.md **Approval gates** → Where to start), not here._

_Planning elicitation is transient. Incorporate confirmed decisions into the relevant plan sections; do not copy raw questions, answers, option labels, or form metadata into this artifact._

## Goal

Restate what the human asked for in your own words. What outcome are we shipping?

## System-level flow

```mermaid
flowchart LR
  user[User] --> entry[Entry surface]
  entry --> service[Service]
  service --> store[(Data)]
```

Replace the placeholder with a mermaid diagram of the end-to-end user/data flow across services. **One** diagram for the whole request; per-feature diagrams live in the Phase 2 plans.

## Feature split

_Ids: `feat-NNN` for features, refactors, chores and other non-fix work; `bug-NNN` (always type `fix`) for bug fixes. Each prefix is numbered separately — see AGENTS.md **Work-item ids**._

- **feat-001 — <name>** _(type: feat)_ — one paragraph describing the deliverable, who it serves, and how it's independently verifiable.
- **feat-002 — <name>** _(type: refactor|chore|…)_ — …
- **bug-001 — <name>** _(type: fix)_ — what is broken today, what it should do instead, and how to reproduce it.

## Visual direction

**Components:** <`uiLibrary` from feature_list.json — e.g. "shadcn/ui (Next.js)", "MUI", or "hand-built". If it was `none`, the library the human chose for this request>

**UI work only.** Where the screens' look comes from: an existing design system, a design file, or — for a new product — the agreed brand feel, density, and tone plus the reference products the screens will draw on (see `.harness/templates/ui-build.md`). For a new product with no design system, propose a **foundation** feature (tokens, app shell, core components) before any screen.

## Cross-cutting concerns

- Migrations, auth changes, dependency additions, feature flags — anything that touches multiple features or services.

## Assumptions

- **[confirmed]** — an assumption the human explicitly confirmed in this thread.
- **[unconfirmed]** — an inference the subagent made without asking. Unconfirmed assumptions require breakdown approval before rows are written.

## Risks / rollout notes

- Deployment sequencing hints (e.g. feature ordering, migration prerequisites, dependency chains).
- Known risks, mitigation ideas, follow-up work.
