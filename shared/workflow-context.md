# Workflow context — roles, detection, resolution

Resolve only the roles needed for this flow. Load guardrails.md and applicable Layer 2 rules before acting. Project rules can only tighten Layer 1.

## The four roles

| Role | Contract (minimum operations) | Needed by |
|---|---|---|
| **Tracker** | `read_item`, `create_item`, `update_status`, `list_items`, `comment` | create-product, create-tasks, do-task, watch-pr (linked card), chaos-engineering |
| **Repo** | local git (`rev-parse`, branch, commit) + optional remote (`create_pr`, `read_pr`, `read_diff`, `labels`) | do-task, watch-pr, chaos-engineering, create-tasks (redundancy scan) |
| **Reviewer** | something that reviews the diff: external bot, agent self-review, or human-only | do-task, watch-pr |
| **Notifier** | `send_message` to a person or channel | do-task, watch-pr, chaos-engineering, watch-health (optional) |

## Reuse within a run

Read each required core once per unchanged revision while fully in context, including chained skills. Reload after edits, context loss or a new session. Group independent reads. Reuse detection and label lists for the same target, workspace and identity. Invalidate on config, branch, auth or capability changes and unexpected failures. Always refresh ownership, blockers, PR head and other mutable preconditions immediately before writes. Never cache credentials.

With section-aware readers, load the card body contract only when creating, executing or auditing cards. Keep lifecycle, concurrency and the selected storage mode for any card operations. Load product discovery and chaos placement only in flows using them. For local git, read pr-flow through Commit. For no git, skip its git mechanics. Always load applicable label rules for platform writes. Fall back to full files when uncertain. Never trim guardrails, autonomy or applicable project rules.

## Resolution order

For each required role, resolve in this order and **stop at the first hit**:

```
1. Explicit argument           (URL/flag the user passed this invocation)
2. Project config              (docs/agents/*.md in the target repo)
3. User memory                 (personal facts: Slack handle, preferred channel)
4. Auto-detection              (see "Detection" below)
5. Question                    (ONE batched AskUserQuestion for all unresolved roles)
6. Default                     (see "Defaults" below)
```

- A user-supplied card URL pins the tracker. If unavailable, ask about that platform or park in automode. Never silently switch.
- Batch unresolved choices before sparring (up to four per call, recommended first). Skip resolved questions. Sparring proceeds one question at a time. In automode use safe defaults for unconfigured roles, park on unresolved requirements.
- End every handoff with a **resolution trace** per used role: `role → value → source (argument | config | memory | detected | asked | default)`. Offer write-back for steps 4–6.

## Detection

Check available operations, permissions and scope on the same connection. Names are hints. Match capability suffixes even with dynamic MCP prefixes. Examples include `get_issue` + `save_issue` + `list_teams` (Linear), `getJiraIssue` (Jira), `create_pull_request` (GitHub), `slack_send_message` (Slack). Any provider meeting the role contract works.

- Repo: `git rev-parse --show-toplevel`, then inspect remote hosts privately. Verify matching CLI authentication (`gh auth status` or `glab auth status`) or MCP access.
- Reviewer: check bot configuration (e.g. `.coderabbit.yaml`) or recent reviews. Verify the actual account before accepting feedback.

## Notifications

For authorized delivery, send one sanitized PR-ready handoff when no watch follows, or use watch-pr § Notifications for approval, lock and silence. Include the verified PR and card links when available, status, validation and next action. Use autonomy.md for parking. Without an authorized target use private chat.

## Defaults

| Role | Default chain |
|---|---|
| Tracker | tracker MCP connected → use it · else `github.com` remote + `gh` with verified Issues access → **GitHub Issues** · else → **local Markdown** (`shared/card-format.md`). Check in order, stop at the first hit. The GitHub Issues default **requires a github.com remote** — a GitLab-only repo without `glab` falls to local Markdown (and the ask should offer authenticating `glab`) |
| Repo | git repo + remote + CLI/MCP → full PR flow · git repo only → local commits, no PR · no git → edit files only |
| Reviewer | external bot detected → wait for it (watch-pr) · else → **agent self-review** (two axes: standards compliance + spec compliance) before PR |
| Notifier | **chat** — a final summary message. Async events (approval, lock, stall) only exist when a real notifier is configured |

When capability detection establishes a usable tracker, trace it as detected. Use default for fallback choices such as local Markdown without a detected tracker. Use defaults without a separate prompt. Report them in the trace. A configured service that fails is unavailable, never an invitation to switch targets.

## Validation (resolved like a role, owned by do-task and chaos-engineering)

Lint/typecheck/test commands follow the same resolution order: `docs/agents/validation.md` → detection (`package.json` scripts — root and per workspace; `Makefile`; commands declared in guideline files) → ask once (write back) → **none**.

When the result is **none**, skills may not silently skip: every handoff that would have run validation must state "no validation configured". A card must never reach `done` without either running the resolved validation or making that statement (see `card-format.md` § Status lifecycle).

**PR size budget**: `validation.md` → guidelines → ask in `/groundwork` → default **500 changed production lines** (disclose fallback). Use one positive integer. Modules can only lower it. Count added and modified production lines, excluding tests, fixtures, mocks, generated code and lockfiles. Apply to H3 splits and pre-commit checks. Oversized exceptions follow pr-flow.

## Observability (resolved like a role, consumed by create-tasks and do-task)

Read `docs/agents/observability.md` first. Otherwise infer logging, metrics and alerts from dependencies, configuration, dashboards and guidelines. Keep the existing stack. Ask only when instrumentation is needed (typically new surfaces, rarely docs or refactors).

If nothing exists, propose an idiomatic structured logger (Node: pino, Python: structlog, Go: slog). New dependencies require name, version and permission. If declined, use structured console output. For `platform: none` specify the logger and state `No dashboards/alerts — no observability platform configured`. Offer write-back.

## Language (conversation vs artifacts)

- Conversation: `conversation:` in `docs/agents/language.md`, else mirror the user. When unset, `/groundwork` asks, saves and mirrors it in the `## Agent skills` stanza of AGENTS.md and CLAUDE.md.
- Team artifacts (cards, PRs, comments, shared notifications): `language:` in `docs/agents/tracker.md`, else the user's language. Keep fixed contract headings.

## Autonomy contract (automode)

Load autonomy.md directly in automode. Escalations park without waiting. Never auto-pick parked cards.

## Write-back

Outside groundwork, offer new or corrected settings once in the final confirmation or handoff. Persist only with consent. Automode lists proposals without waiting or writing. Keep team settings in `docs/agents/`, personal preferences and identifiers in user memory only. Never weaken Layer 1.

## Missing platform the user wants

Explain the harness's connector setup. Refresh capabilities if supported, otherwise suggest a restart. Save only approved decisions. Never scrape or simulate a platform API.

## Config files read by this document

Written by `/groundwork`, all optional, all in the target repo:

```
docs/agents/tracker.md      # tracker + scope · product_docs · base_branch · language (artifact language) · states (Mode A mapping)
docs/agents/labels.md       # role → actual label map (see pr-flow.md)
docs/agents/reviewer.md     # <bot login> | self-review | human-only · watch: on|off · escalation (over-budget review target)
docs/agents/notifier.md     # channel + target
docs/agents/language.md     # conversation: — the language skills use with the user (artifact language lives in tracker.md)
docs/agents/validation.md   # lint / typecheck / test commands per workspace · PR size budget
docs/agents/observability.md # platform · logger · conventions (event naming, dashboards/alerts location)
docs/agents/guardrails.md   # optional — Layer 2: extra protected paths / forbidden ops (see guardrails.md)
```

Keep the project's AGENTS.md and CLAUDE.md as thin indexes pointing to config and guidelines, plus the language mirror.

Resolve each skill against its own arguments and current target. Reuse only verified inputs under the same-run rules above.
