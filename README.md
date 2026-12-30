# PhaseCraft 2.0

PhaseCraft is a framework for building high-quality, maintainable software with Claude Code.

You talk to one main session, the **operator**. It records what you want. Then it hands each piece of work to a fresh worker session with one role: product manager, UI designer, architect, planner, developer, security reviewer, QA engineer, researcher, or codebase analyst. Work moves in **phases** - a set of features built and verified together. Each phase is built, reviewed, and tested before the next phase builds on it.

Each worker produces artifacts as per its role, and these artifacts are stored in the repo - feature specs, test specs, UI/UX specs, architecture, plans, code, tests, review reports, research findings, and so on. Appropriate artifacts form the bulk of the context for future sessions, keeping things maintainable over time.

The operator asks before it assumes. It records what you decide. It brings back only what needs your attention.

## Core Principles

- Generated artifacts (specs, architecture, etc.) and decisions live in the repo, providing context for long term maintainability across sessions.
- Scoped agent roles mean each output has clear ownership and session context stays focused on one kind of work.
- Each phase of work is bounded based on dependencies and sized to fit reasonably within a session's context.
- Controlled autonomy and intent-driven development, with guardrails and review loops.
- Independent verification: no worker checks its own work. The operator runs the build checks itself. Separate roles review architecture, security and test coverage. Every review and UAT starts in a fresh session. UAT tests the running product as a user would.

## Coming from PhaseCraft 0.x

PhaseCraft 2.0 is a major rewrite of PhaseCraft 0.7. There is no migration path. A project already under way on 0.7 finishes on 0.7; use 2.0 for new work. For what triggered the rewrite, see [Why 2.0](#why-phasecraft-20).

## Getting started

You need Claude Code, git, and Python 3. Pushing branches or opening PRs needs your code host's CLI, such as GitHub CLI (`gh`). UAT of a web interface uses Claude’s built-in browser, which is available when you run Claude Code in the Claude desktop app. A cloud session, such as a scheduled routine, can use the Playwright MCP server instead (see Maintenance and autopilot).

If your repo has been running another SDLC agentic process, finish or drop its work in flight first. Rename an existing CLAUDE.md or .claude/ folder with a -prior suffix.

1. Copy `CLAUDE.md` from PhaseCraft to your repo root.
2. Copy PhaseCraft's `claude/` folder to your repo root and rename the folder to `.claude/`.
3. Start a Claude Code session in the repo. (`.claude/settings.json` sets `"agent": "operator"`, so every session starts as the operator.)
4. Send a first message: say "onboard this project", or say what you want built. The operator checks the repo first. On a new repo it offers greenfield onboarding; on a repo with code, brownfield onboarding runs before anything else (see below). You confirm what it sets up.
5. Once onboarding is done, tell the operator what you want built, if you have not already. It shapes the intent with you and writes it to an intent file. Work starts once you confirm it.

Later sessions also start with your first message. The operator reads the tracker. It then carries on with the task you give, or tells you where things stand and recommends the next step.

**Permission mode.** Workers inherit the session's permission mode. If you run the operator under accept-edits or bypass-permissions, every worker it spawns edits files unattended under that mode. Choose the mode with that in mind.

## Onboarding

Onboarding sets up the files every later session relies on. It runs once per repo. It ends when the operator writes `TRACKER.md` at the repo root. As later work progresses, the operator writes to the Tracker to record where things stand: phase status, verification state, in-flight work, open decisions. The Repo map (`REPO-MAP.md`) at the repo root records where everything lives.

**Greenfield** — no application code yet. The operator asks about the project, its users, its domain, its constraints, and whether it has a user interface. With your approval, it then writes the domain context, a project README, the repo map, the coding standards, and the tracker.

**Brownfield** — application code exists. Onboarding is required before any work, even if you give a task. The operator lists the repo's existing docs. A codebase analyst reads the code, runs the tests and the application, and derives what is missing: architecture files, a behaviour inventory, coding standards, and a repo map. You confirm each one.
- Existing code is the accepted baseline. It is not treated as verified.
- Existing code is not specced up front. An area gets specs when work first touches it.
- If the repo carries another process's records, open fixes and open decisions carry over with your confirmation.

A task you gave at the start proceeds once onboarding is confirmed.

## How work flows

```
specs → UI design → architecture → plan → per phase: build → architecture review, security review, and QA review, in parallel → UAT
```

- **Discussion stages.** You discuss specs, UI design, and architecture with the operator. It records the outcome in a brief. A worker writes the formal artifact from that brief. UI design is skipped for a project without a user interface.
- **Specs are versioned.** Each spec change gets a change note and a git tag, `prd-v{version}`. The type of each change decides what runs next. New and changed features go back through design and architecture. Clarifications go straight to the planner.
- **Phases and gates.** The planner divides features into phases. Each phase has a short random ID, such as `3fa91c`; the order of the plan sets the sequence, not the ID. The operator names a phase to you by its short name from the plan. Each phase passes up to five gates: build; then architecture review, security review, and QA review, in parallel; then UAT. Security review and UAT run where the plan says they apply. UAT drives a browser, so it covers web interfaces only. The build gate passes on verification output the operator produces itself, not on the developer's word. Any code change sends the phase back through its reviews.
- **Findings.** Critical and Major findings are fixed in one batch, then reviewed again. Minor findings never block. UAT and QA rate a finding by its effect on the user, so a small one, such as different wording that need not be exact, is Minor even where the spec says otherwise. When you accept a Minor deviation, the spec is corrected to match the product, with no redesign, rebuild, or repeat review.
- **Completed phases are frozen.** A defect found later is fixed as forward work in a later phase.
- **Wider UAT.** A user flow that spans phases is tested end to end once its last phase is complete. A full UAT runs when the intent's work is complete.
- **UX review.** Every 5 completed phases, counted across intents, or on request, the UI designer uses the running application as a first-time user would. It checks that each persona can reach its goals with no training or instructions. The findings come to you and block nothing. You choose which become work.
- **Full architecture review.** Every 5 completed phases, on request, or in a maintenance run after new phases have completed, the architect reviews the whole codebase, across phases. It finds the drift, duplication, and eroded design that phase reviews cannot see. Its serious findings become carry-forward fixes. 

To change the number 5 for both reviews, tell the operator.

**Sessions stay short on purpose.** A session's context fills up with discussion and worker handoffs. As it fills, quality drops. When Claude Code compacts it, detail is lost. So a discussion stage where you weighed options or changed direction ends its session, and a session builds at most 2 phases by default. A stage your intent already settles runs on without a break. You can change that number in the intent. At a limit, the operator stops at a clean boundary and asks you to start a new session. The tracker and the other files carry everything across, so nothing is lost.

## Your intent and what reaches you

Work runs on a confirmed intent file the operator records under `/intents/records/`. It holds:

- What you want, and why.
- Boundaries: what the operator must not do, touch, or decide alone.
- Review preference: pause for your review at the end of each discussion stage and each phase, or run through.
- Models: the default, or a model for named roles.
- Number of phases per session.
- Delivery options: commit only, push a branch, or push and open a PR.
- The branch the work goes on: `phasecraft/NNN--slug`, mirroring the intent file, unless you name another. After onboarding, the operator never commits on the default branch. Where the repo has a code host, the operator opens a draft PR for the branch when you confirm the intent (see Working in a team).

You can bring issues from your code host into an intent. The operator records them in the intent file and keeps their status in step with the work. An issue on its own is never a confirmed intent. Bug reports are different: issues labelled `autofix` are checked against the current specs and fixed as forward work. Say "pick up the autofix issues", or let maintenance take them.

Your answers to the operator's questions are appended to the file. A change of intent replaces it with a new file; the work stays on the same branch. The intent file is the contract the operator answers to. It is also how a new session knows what you authorized.

Irrespective of the review preference, the following always come to you:

- Any decision the operator cannot settle based on the intent.
- UAT deviations rated Major or Critical, and any other that the operator is unsure about. With no one present in an unattended session, a deviation found from an issue you labelled `autofix` counts as already seen, and a Major deviation against a clear spec is fixed and listed in the PR; Critical ones still wait for you.
- Changes to Non-Negotiables — architecture decisions marked as costly to reverse — and security decisions that change cost, the risk you accept, or what the app's end users must do.
- A phase whose same gate still finds problems after two rounds of fixes.
- A proposed corrective-only phase, for fixes that have piled up. Two cases add and build a corrective-only phase without asking: maintenance with no one present, and bringing the default branch into an intent's branch when that needs a code conflict resolved, or a fix for something it broke, and no phase is left to build.
- Moving a task to a cheaper model.

You can also report problems you find yourself. The operator passes them to a UAT run, which checks them against the specs.

The operator never pushes to the default branch and never force-pushes. It opens a PR for review, or marks a draft ready, only when the full UAT is CLEAR and no Critical or Major fix is still open, unless you tell it to open the PR anyway. It merges a PR only when you tell it to merge that PR in the current session, and only after the PR's checks pass.

## The roles

The operator invokes the required worker role as a sub-agent, for each task needed. You never need to invoke them directly.

| Role | Does |
|------|------|
| operator | The main session. Intent, briefs, sequencing, tracker, gates, verification runs, spec versions, delivery. Never does role work. |
| product-manager | Feature specs, test specs, NFRs — and UAT of the running application. Never reads code or architecture. |
| ui-designer | Personas, UI/UX spec, conversational interface spec, mockups. Reviews whether the running application is clear to a first-time user. |
| architect | The architecture files, including security decisions. Reviews each built phase against them, and for maintainability. Reviews the whole codebase in a full review. |
| planner | Divides features into dependency-ordered phases, sized to fit a session. |
| developer | Implements a phase with tests. The only role that writes to the code root. |
| security-reviewer | Reviews each security-relevant phase for weaknesses. Fixes nothing. |
| qa-engineer | Audits test coverage against the specs. Writes no tests. |
| researcher | Answers one question from the web. Gets the question only (no project context); findings go to the operator alone. |
| codebase-analyst | Brownfield onboarding only. Derives artifacts from an existing codebase. |

Each role has its own tools and read/write boundaries. Specs stay free of implementation, reviews stay independent, and acceptance testing stays black-box.

## Repo layout

This is the default layout. On brownfield, the operator may set a different code root or specs root, and records them in `REPO-MAP.md`. The layout under each root stays the same.

```
CLAUDE.md              shared rules every session loads
TRACKER.md             where things stand (operator-written)
REPO-MAP.md            where everything lives; binding conventions
CODING-STANDARDS.md    code and commit standards, verification commands
DOMAIN-CONTEXT.md      domain expertise the roles assume
/prd/                  specs, summary, change notes
/ui/                   design artifacts and mockups
/arch/                 architecture files
/plan/                 phase plan
/app/                  the product (code root)
/intents/              intent files and briefs
/research/             research findings (operator-only)
/.agentic-reviews/     review and UAT reports, build reports, changed-file lists, verification output
/.claude/              agents, templates, skills, settings
```

## Models and cost

The operator runs on the model you start the session with (`model: inherit`). Each worker role runs on Opus by default, set in its role file. The architect, planner, security reviewer, and QA engineer run at high effort, set in their role files. The others use the session default. Effort cannot be changed per task.

To use another model for a role, say so in your intent, for example "architect on Fable". The operator records it on the intent's `Models` line and starts that worker on it. Roles you do not name stay on Opus. While drafting the intent, the operator may recommend a stronger model for a role, with the reason and a caution about the cost. If you name a model below Opus for architecture, reviews, or UAT, it warns you that this may weaken that role. Either way, it records the model only if you confirm. With your confirmation, the operator may also move a single mechanical, fully specified task to Sonnet. It never does this for architecture, reviews, or UAT, and it records any such move in the tracker. Unless you choose otherwise, expect Opus-level token use for workers. Phase sizing keeps each worker well inside one session.

To run the operator on a specific model, start the session with it, for example `claude --model fable`, or pick it with `/model`. A scheduled routine uses the model set on the routine.

## Maintenance and autopilot

Two modes keep the project moving, in a session or on a schedule:

- `maintenance` keeps the codebase healthy. It runs a full architecture review if a phase other than a corrective one has completed since the last run, or none has run yet, takes up open issues labelled `autofix`, and builds open carry-forward fixes in a corrective-only phase.
- `autopilot` builds the planned phases in order, under a confirmed intent whose review preference is run through.

### Running them

In a session, say "run maintenance" or "run autopilot".

To run one with no one present, create a Claude Code routine on the repo with a schedule trigger, the model you want for the operator, and the prompt `No user is present. Run maintenance.` (or `Run autopilot.`). Schedule the two so they never overlap. A routine runs without asking for approval. What it can reach is set by the repo, its cloud environment, and the connectors you include, so remove connectors it does not need.

### With no one present

- **One branch, one PR.** All work goes on one `claude/phasecraft/{date}` branch, pushed after every step whatever your intent's delivery setting. Its draft PR is marked ready once it passes UAT. While that PR is ready for review, nothing more is added to it. Neither mode ever merges. So autopilot delivers at most one session's phases — 2 by default — per PR you merge; raise the phases-per-session number in the intent to get more per PR.
- **Your own work.** Attended work stays on its own branches. A routine's branch is one more parallel branch (see Working in a team). Its PR lists the phases it builds. No other branch builds those, or the phases after them, until you merge or close that PR.
- **Discussion stages** stay with you.

### When it needs you

Anything that needs you gets the `needs-human` label, on the issue or PR it concerns, or on a new issue. Answer there; the next run picks it up. Each attended session also lists what is waiting.

A routine acts through the GitHub account of whoever set it up, and GitHub does not notify anyone of comments made through their own account. To be notified, copy `.claude/templates/needs-human-notify.yml` into `.github/workflows/`. Whenever the label is added, it mentions the repo owner. To mention someone else, add a repository variable `PHASECRAFT_NOTIFY` with their GitHub handle, under Settings → Secrets and variables → Actions → Variables.

### UAT with no one present

The cloud session needs a browser, and your application must start there from the repo. Otherwise UAT waits for an attended session.

- Copy `.claude/templates/mcp.json` to `.mcp.json` at the repo root, and replace `{version}` with a pinned Playwright MCP version. Add `"enabledMcpjsonServers": ["playwright"]` to `.claude/settings.json`, so the session does not wait for approval.
- The routine's cloud environment, edited from its settings on claude.ai, needs three things: a setup script that installs the Chromium build that version expects; your app's secrets as environment variables; and, if a download is blocked, its hosts added to the network allowlist.
- Check the first run's transcript. A green run status does not mean UAT ran.

## Optional Configuration (use with caution)

**Permission prompts.** Worker boundaries do not pre-approve shell commands; Claude Code still asks. To avoid repeated prompts, you could add your test, build, and verification commands, and the prd-version script, to `permissions.allow` in `.claude/settings.json` (shared) or `.claude/settings.local.json` (personal). For example:

```json
{
  "permissions": {
    "allow": [
      "Bash(npx vitest run:*)",
      "Bash(.venv/bin/python3 -m pytest:*)",
      "Bash(python3 .claude/skills/prd-version/prd_version.py:*)"
    ]
  }
}
```

**Plain session, without the operator.** Remove the `agent` line from `.claude/settings.json` for that session, and restore it afterwards. Personal overrides go in `.claude/settings.local.json`, which is not committed and takes precedence over the shared file.

## Working in a team

Everything that matters is in files in git: the tracker, intent files, briefs, and reports. Commit and push per the intent's delivery setting. Another engineer can then pick up the project by starting a session; the operator orients from the repo map and the tracker. Coding standards live in `CODING-STANDARDS.md`. If you have not filled in a stack-specific section, the developer adds one at the first build.

### Parallel intents

Two or more people can each run an intent at the same time, on separate branches, when the intents touch different parts of the product. This needs a code host (e.g. GitHub) and its CLI.

- **Draft PRs show who is doing what.** The operator opens a draft PR when you confirm an intent. The PR body lists what the branch has claimed: its intent number, its PRD versions, its feature numbers, the phases it builds, and the carry-forward fixes it takes. Every operator reads the open PRs before it takes a number, a phase, or a fix. A fix another PR has taken does not hold up your own PR.
- **The operator suggests parallel work.** While drafting an intent, it says whether the intent can run alongside the open ones, judged by what their PRs claim. Where parts of a draft touch different features and do not depend on each other, it may suggest splitting the draft into separate intents. You get to decide.
- **The intent file is always pushed**, even with delivery set to commit only: when you confirm it, and then each amendment with the work it settles. That push carries the branch's commits so far.
- **Spec work runs on one branch at a time.** A `prd-in-progress` label on the PR shows whose turn it is. The other intents wait for spec work only; their builds go on. If you accepted a deviation and its spec correction is waiting for that turn, your PR stays a draft until the correction is made.
- **Overlap comes to you.** If any two open intents change the same feature, the operator asks you before design or planning runs on it.
- **Syncing.** Once the default branch has moved, an intent branch merges it in before its next phase is built, and always before its full UAT. Conflicts in code are resolved as part of that next phase's build, so its reviews and UAT cover them; with no phase left, a corrective-only phase carries them.
- **PRD versions stay in order.** If any other intent lands a higher version first, an integration version joins the two.
- **Dropping an intent.** Close its PR. Its claims are released, and the numbers it used stay as gaps. Close stale draft PRs too: an open PR keeps its claims.

Name your intent when you start a session, and the operator switches to its branch. If you don't name one, it picks your only open intent, or asks you.

If the same person runs two intents at once, run each in its own environment, such as a cloud session. Two local worktrees share the machine's ports and local data stores, so their applications clash when both start. A session in a worktree releases its branch when it ends, so a later session can check it out. Work after that goes in a new session.

Without a code host, run one intent at a time. When you move a local project to a code host with an intent in progress, push the default branch and the intent's branch, then start a session on that intent before anyone starts a second one. The operator opens its draft PR and records the numbers it already uses.

## Updating the framework

Copy the new `CLAUDE.md` over the old one. From the new `claude` folder, copy agents/, templates/, skills/ and PHASECRAFT-VERSION into your `.claude` folder, replacing the old ones. Keep your local settings files.

Sessions pick up the changes on their next start. Existing artifacts and reports are unaffected.

From version 2.5.0-beta (finish any phase in progress before you update), UAT and QA rate findings by their effect on the user. UAT has a new verdict, INCOMPLETE, for a run that left something out. A UX review is new, and it and the full architecture review run every 5 completed phases. In an existing project with 5 or more completed phases, both run once the next phase completes. Reviewers take their files from a list the operator writes from git. The operator updates `.gitignore` and the repo map on its next session. The architecture now states what happens when two requests change the same data at once; the first reviews after updating may ask for this. The UI designer now makes mockups itself, as HTML files.

From version 2.4.2-beta, a phase's architecture review, security review, and QA review run in parallel.

From version 2.4.1-beta, the operator switches to your intent's branch at session start, and a session in a worktree releases its branch at session end. While drafting an intent, the operator may recommend a model for a role, and may suggest running or splitting the intent in parallel.

From version 2.4.0-beta, the operator runs on the model of the session or routine that starts it, and an intent can name a model for each role (see Models and cost).

From version 2.3.0-beta, a PR’s claims also list the phases its branch builds, and a routine’s open PR no longer stops other builds. The tracker’s Phases table gains an Intent column, which the operator adds on its next update. Two skills are new, `sync` and `research`.

From version 2.2.0-beta, two or more intents can run at once (see Working in a team). The operator now opens a draft PR for every intent where the repo has a code host. New phases get random IDs in place of numbers. Phases, PRD versions, and reports that already exist keep their numbers and names. In a project with open carry-forward fixes, run one session after updating and merge its work before a second intent starts, so every open fix has one ID.

From version 2.1.2-beta, verification output is not committed. In an existing project, add `/.agentic-reviews/build/verify-phase-*.txt` to `.gitignore`.

## Why PhaseCraft 2.0

PhaseCraft 0.x told models how to work: step lists, entry banners, orchestration modes, and fourteen slash commands. Current models get the defaults right without that. Extra mechanics also cost context and crowd out the model's judgement. 2.0 replaces mechanics with intent:

- Outcomes are stated. The steps are the model's.
- Formats are fixed only where two sessions must interoperate. For instance: the tracker, reports, the plan, and the runtime handle.
- Firm rules remain only where models tend to cut corners or where a mistake is costly to undo. Examples: weakening tests to pass, quiet scope changes, and touching live cloud resources.

Each session loads only the shared rules and its own role file. The operator reads a skill only when the work calls for it.
