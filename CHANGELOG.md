# Changelog

Every change that should reach installed users gets a version bump here and in `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, and `skills/workhorse/metadata.json` — Claude Code keeps users on a pinned version until it changes. The self-test fails when they disagree. Merging a new version to `main` publishes its GitHub release automatically (`.github/workflows/release.yml`), with that version's entry here as the notes.

## 1.5.0 — 2026-12-19

### Changed

- **Direct, concise communication.** A new **Communication** section at the top of AGENTS.md tells the agent to lead with the point, use short sentences and plain words, be concrete, and cut filler, hedging, and repetition, without dropping facts. It covers messages, plans, progress notes, commits, PR bodies, and subagent reports. The Planner and Reviewer follow the same rule.
- **Bug fixes get their own ids.** The planner now gives a bug fix a `bug-NNN` id instead of `feat-NNN`, with its plan at `.harness/plans/bug-NNN.md`. A bug fix is something that already exists but doesn't behave as intended or documented. Everything else stays `feat-NNN`: new behaviour, refactors, chores. Each prefix is numbered separately, so the first fix is `bug-001` however many features exist. A `bug-NNN` item always commits as `fix`. AGENTS.md defines the rule under **Work-item ids**.
- **Bug plans document the bug.** Every `bug-NNN` plan opens with a required `## Bug report`: one short line each for the bug, where it happens, steps to reproduce, actual and expected behaviour, and cause (impact optional). Acceptance criteria must include the steps now giving the expected behaviour, and the Reviewer runs them.
- **Validation.** `featId` accepts `feat-NNN` or `bug-NNN`, and `planFile` must be named after the row's `featId`. These are errors: a `bug-NNN` plan without a `## Bug report` section, and a `bug-NNN` plan whose `commitType` isn't `fix`. A `feat-NNN` plan with `commitType: fix` is a warning, so existing harnesses still validate.

## 1.4.0 — 2026-11-19

### Changed

- **Cheaper browser reviews.** The Reviewer's new **Browser economy** rules have it find elements with `browser_find`, confirm outcomes with targeted reads (`browser_find`, `browser_evaluate`, console and network logs), take a full `browser_snapshot` only when lost, fill forms in one call, and screenshot only for criteria about appearance. On a test page with a form and a 150-item list, a full snapshot was 20,459 characters; finding the button with `browser_find` was about 340, and confirming the validation error 319.
- The bundled Playwright server now runs with `--snapshot-mode none` and `--console-level error`. Actions no longer write a full snapshot file and link to it after every step, so there's no page dump to open by reflex.
- **Cheapest channel per criterion.** Data, persistence, and API outcomes are checked over HTTP or the network log; the browser is for what a user sees and does. On-screen criteria are still observed on screen.
- **Scoped re-reviews.** After a `fail`, the agent resumes the same Reviewer with the files it changed. The Reviewer re-checks the failed and unconfirmed criteria plus anything the changed files could affect, and carries earlier passes over as `evidence: carried`. A fix that touches shared code (layout, router, store, API client, global styles, config, dependencies) still gets a full review.

### Fixed

- **Browser output no longer shows up in git.** The Playwright server writes console logs, snapshots, and unnamed screenshots to `.playwright-mcp/` in the project. Setup and upgrade now keep it out of git: a `/.playwright-mcp/` line in `.gitignore` with repo storage (committed with the harness, so every clone is covered), or an entry in the `.git/info/exclude` block with local storage.
- **Browser install instructions.** The README pointed to a `browser_install` tool the bundled server doesn't have. It now says Chrome is required and, if it's missing, to run `npx playwright install chrome` — the same command the server's error message gives.

### Added

- **`reviewerModel`** in `feature_list.json` (default `inherit`) runs the Reviewer on a different model, e.g. `sonnet`. Set it by saying *"reviewer model: sonnet"*. If the model isn't available, or the tool can't pick a subagent's model, the review runs on the session's model and the agent says so once.

## 1.3.0 — 2026-11-18

### Added

- **Local storage.** Setup now asks where the harness files live. **In the repo** (default, unchanged) commits them with the project. **Local only** (`--storage local`) writes the same files to the same places but lists them in the clone's `.git/info/exclude`, so nothing harness-related reaches a commit or pull request. Planning, review, and resuming across sessions work as before; the state stays on that machine. The choice is recorded as `"storage": "local"` in `feature_list.json` and made once, at setup.
- In local mode the agent skips the `chore: set up Workhorse harness` commit, never force-adds harness files or runs `git clean -x`, and summarises plans in pull request bodies instead of linking files reviewers can't see.
- When the repo already commits its own `AGENTS.md` or `CLAUDE.md`, local mode puts the harness instructions in `CLAUDE.local.md`. The scaffolder refuses to start if any harness file is already committed, and validation fails if one gets committed later. Validation and upgrade recognise `CLAUDE.local.md`, and upgrade restores the exclude block if it's missing.

## 1.2.1 — 2026-11-04

### Fixed

- **`--flag=value` keeps values that contain `=`.** The scripts' argument parser cut inline values at a second `=`, so `--commands=CI=1 npm run lint` became `CI` and `--branch-pattern=feat/<a>=<b>` lost its tail, with no error. It now splits on the first `=` only. Reported in #1.

## 1.2.0 — 2026-10-28

### Changed

- **Choosing a component library is its own question.** With no library detected, `uiLibrary` is now `none` — *not chosen yet*, not an opt-out. At the first request that builds UI, the planner asks which to use, separately from the visual-direction question: the shadcn flavour for the stack first and recommended, another established library if one fits, and hand-built components last as an explicit opt-out. The answer is written to `uiLibrary`.
- Opting out of component libraries is now `hand-built` (previously `none`).
- The visual-direction question covers the look only; its options never decide the component library.

## 1.1.0 — 2026-10-28

### UI building

- New **UI build guide** (`templates/ui-build.md`, copied to `.harness/templates/`): every UI feature builds against a design source — design file (Figma via MCP), mockup, existing screen, or **reference research** (study 2–4 products known for the screen type plus platform guidelines, borrow patterns, never branding, recorded in the plan for approval). Covers visual direction for new products, a foundation feature, take-stock-first, a fixed build order, a required look-while-building screenshot loop, and craft and copy rules.
- Plans gain a **UI design** section; overviews gain **Visual direction**. The Reviewer fails missing states and accessibility basics.
- **Component library by default:** new `uiLibrary` setting (`--ui-library`). Defaults to `shadcn` — the shadcn flavour for the stack: shadcn/ui, shadcn-vue, shadcn-svelte, spartan/ui, shadcn-solid, or Basecoat — and never hand-builds what the library ships. An existing library (MUI, Chakra, …) is detected and kept; `none` opts out. Upgrades merge a missing `uiLibrary`.
- **Working from a design:** an approved Figma or mockup is binding on structure and flexible on pixels. Precedence is accessibility, then the design, then the design system, then craft rules and the design pass (gap-filling only). The planner turns the design's structure into acceptance criteria, so structural departures fail review; cosmetic ones warn. Deliberate departures are recorded in the plan. Figma via MCP feeds tokens and screenshot comparison; a Figma link without the MCP means ask, never guess.
- **Design gaps:** what the design doesn't show is listed under **Design gaps** at plan approval and filled with behaviour, never new content; big gaps are asked about first; with a design, the design pass stays functional; accessibility changes to the design are named in the commit overview and PR.
- Bundles two design skills, vendored unmodified and pinned by commit in `vendor.json`: **`emil-design-eng`** (Emil Kowalski — polish, interaction, animation) and the official **`shadcn`** skill. `tools/sync-vendored-skills.mjs` updates them; licenses and notes in `THIRD_PARTY_NOTICES.md`.
- Both bundled skills are explicit parts of every UI task (step 1 of Completing a feature), and each UI task leaves a `progress.md` trace line saying which library components were used and whether the design pass ran.
- Gotchas #42 (built a UI from nothing), #43 (hand-built components a library ships), #44 ("improved" an approved design).

### Changed

- Harness setup ends with a one-line handoff — *"Workhorse is set up — supervised mode, pull requests target `main`. What would you like to build?"* — instead of a recap. The agent checks `init.mjs` itself, and the harness files are committed automatically as the first commit on the first feature branch.
- The `workhorse-reviewer` and `workhorse-planner` subagents inherit the session's model instead of pinning Opus.
- The README describes Workhorse by what to say to the agent, not which scripts to run.

## 1.0.0 — 2026-10-28

First release. Workhorse is a plugin for Claude Code and Cursor that sets up and audits the harness a coding agent works inside.

### Plugin

- Installs in **Claude Code** (`.claude-plugin/`, with a marketplace manifest) and **Cursor** (`.cursor-plugin/`) from one repository. The skill also works standalone from `skills/workhorse/`.
- Bundles **Playwright MCP** (`@playwright/mcp@0.0.83`, headless, isolated profile) so the Reviewer can observe UI behaviour.
- **`workhorse-planner`** and **`workhorse-reviewer`** subagents with editing tools removed, so they can't change code (enforced in Claude Code; instruction-level in Cursor). Their rules live in the harness's `AGENTS.md`, which they read themselves.

### The harness

- **Setup** writes `AGENTS.md` (or `CLAUDE.md`), `feature_list.json`, `progress.md`, `session-handoff.md`, `init.mjs`/`init.sh`, and `.harness/` with plan templates. Settings: `approvalMode`, `integrationBranch`, `branchPattern`, optional `prHost`.
- **Planning before code:** a two-phase planning subagent clarifies the request with structured questions, writes an overall plan for approval, then per-feature plans with acceptance criteria and **task specs** — the implementation contract a fresh session works from, with **How to observe** steps.
- **Feature delivery:** one task at a time, then one Conventional Commit per feature with a `Tasks:` trailer and the commit hash recorded as evidence.
- **Verification without tests:** `node init.mjs` runs static checks per task and `node init.mjs --build` runs the build before pushing. The **Reviewer** is the behaviour check: it drives the running app against the acceptance criteria before each commit. A failed review is never committed over; behaviour it couldn't observe blocks until fixed or explicitly accepted. Every committed feature records a `reviewVerdict`.
- **Batched push:** features are committed as they finish and pushed at the end of the queue, every 4 features, or on request.
- **Pull requests** through `gh`, `glab`, or `az repos`, detected from the git remote; push-only when none is available.
- **Approval modes:** `supervised` asks before every commit, push, and PR; `autopilot` doesn't. Hard rails apply in both: a failed quality gate, a protected branch, a vulnerable dependency, an unresolved review failure, or behaviour nobody verified.
- **Keeping it healthy:** validation scores a harness across instructions, state, verification, scope, and lifecycle; upgrades refresh the instructions inside `harness:managed` markers without losing tasks, plans, or progress; a benchmark produces a shareable HTML report.
- **References** on memory, context, tool safety, multi-agent coordination, lifecycle, and 41 documented failure modes ("gotchas").

Derived from [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) (MIT).
