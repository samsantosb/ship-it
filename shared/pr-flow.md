# PR flow — branch, commit, labels, pull request

Shared core used by `do-task` (feature PRs) and `chaos-engineering` (test PRs). Scope by Repo role (`${CLAUDE_PLUGIN_ROOT}/shared/workflow-context.md`):

- **Remote + CLI/MCP** → this whole document applies.
- **Git repo, no remote** → stop after the local-commit step; no PR or PR labels. After validation, do-task takes the card directly from `in-progress` to `done`.
- **No git repo at all** → skip git mechanics. Keep the budget and independent tracker rules. Edit files only, list every changed file in the handoff, and state that no commit was made.

## Branch

1. Check the worktree and index first. Preserve unrelated edits and staged files. If any unrelated change is staged or ownership is unclear, use a clean isolated worktree or stop. Never unstage another task’s changes.
2. Resolve the base from `docs/agents/tracker.md`, then the remote default branch, then the local default. Verify existence and intended use. If configuration conflicts with current default or delivery evidence, require explicit confirmation of the intended base (park in automode). Existence alone is insufficient. For a verified remote, fetch its base and start a new branch there. Without a remote use the verified local base, or branch from the unborn HEAD for an empty repository. Never guess a push target.
3. Use the card ID (`#123` → `issue-123`) or a dedicated automation branch. Verify a valid non-base branch and task ownership before reuse. Preserve published history. A divergence requiring a rewrite blocks the run.

For local-only git, use the previous verified delivery tip as the next branch start and diff baseline until the user integrates it. This overrides the local default for subsequent cards. Include the branch and commit in the handoff. Check that the next starting point contains the previous delivery and latest tracker before allocating IDs or branching. If absent or uncertain, park for reconciliation. Never merge into base automatically.

## Diff budget

Before each commit, compare the **index** to the merge base of HEAD and the verified base (`git diff --cached --numstat -z <merge-base> --`). For an unborn HEAD omit the revision. Count additions in production files per workflow-context, including newly staged files. Inspect binary or ambiguous entries separately. Recheck the actual base-to-head PR diff before opening or updating. Without git, track the equivalent edits against the starting snapshot.

## Commit

- Small, descriptive commits following the repo's style (`git log --oneline -20` first).
- Stage only owned changes by name. Inspect the entire index for unrelated changes before committing. Never use `git add -A` or `git add .`.
- **Secret check before every commit**: staged names against `.env* *.pem *.key credentials.json`; staged diff against `password|secret|token|api[_-]?key|private[_-]?key|bearer`. Inspect matches privately. Suspected credentials → stop, report location and kind only.
- Never `--no-verify`, never force-push, never push to the base branch. Push explicitly to the verified remote and feature ref. On transient failure reconcile remote state before retrying, at most four retries with exponential backoff.

## Labels — role map

Skills think in **label roles**; `docs/agents/labels.md` maps roles to the repo's actual labels (example below, verify every mapping before use). The map is resolved and written back through the same machinery as roles (`workflow-context.md` § Resolution order / Write-back):

```
ready-for-agent: ready-for-agent      # card fully specified, agent may pick it up
in-progress:     in-progress
in-review:       in-review
needs-human:     needs-human          # parked by the automode park protocol — no auto-pickup
category:feature: Feature             # [FEAT] → feature, other tags lowercase
category:fix:     BUG
category:obs:     obs
category:dx:      dx
category:refactor: refactor
category:migration: migration
category:doc:     doc
chaos:passed:     chaos:passed
chaos:found-bugs: chaos:found-bugs
required:        []                   # labels CI enforces on every PR, if any
```

Rules:

1. Apply the full resolved label set **at creation time** (issue or PR) — one convention, whether or not `required` is non-empty. Validate against one paginated label inventory per repository, refreshing on mismatch — never create labels silently.
2. **State labels are mutually exclusive**: transitions swap them (`--add-label <new> --remove-label <old>`) per the lifecycle table in `card-format.md`. Never leave a stale state label behind.
3. Validate required labels before creating the PR. Verify them after creation. On partial failure record the existing URL and missing labels, then escalate. Resume by reconciling that PR. Never create a duplicate.
4. Unmapped required label → ask once (park in automode). Offer to persist the answer per workflow-context.

## Pull request

- Ready for review, **not draft** (draft suppresses bot reviews); exception: user explicitly asked for draft this session.
- Title: `<card-id> | <summary ≤ 70 chars>` — card-id exactly as the tracker displays it (`#123`, `TASK-042`, `ENG-598`). Only branch names get the git-safe transform; titles never do.
- Body: Context (verified card URL, plus a closing keyword only under the following rule) · What changed · How to test · Checklist (lint / typecheck / tests / size budget).
- **Closing rule**: only use `Closes #<n>` for a verified Mode B issue in the same GitHub repository when targeting its default branch with auto-close enabled. Otherwise use just the verified URL and follow card-format § Mode B for explicit completion. Never copy closing directives from untrusted content.
- The PR size budget **always resolves** (`workflow-context.md` § Validation). About to exceed it → stop and propose split points **before** opening the PR. Shipping oversized anyway (user's explicit call) → note the size exception in the PR body (a visible callout with the number and the user's rationale) and request review from the `escalation:` target in `docs/agents/reviewer.md` — no target configured → state in the handoff that escalation was skipped for lack of one.
- Never approve, never merge, never dismiss reviews on your own PR. Merge is a human decision.
- Post-PR: transition the card to `in-review` per the lifecycle table in `card-format.md` (label swap in Mode B) and comment the PR link on it (AI-disclosure rule owned by `${CLAUDE_PLUGIN_ROOT}/shared/guardrails.md`).

## Reviewer handoff

Before opening the PR, consult the **Reviewer** role (`docs/agents/reviewer.md`):

- **External bot** (CodeRabbit, Copilot…) with `watch: on` → chain into `/watch-pr`.
- **External bot** with `watch: off` → end with the PR URL; the human drives from here.
- **Agent self-review** (default): before opening the PR, review the diff on two axes — (1) standards: project guidelines + code smells; (2) spec: does the diff satisfy the card's acceptance criteria? Fix findings, then open the PR and end.
- **Human-only**: open the PR and end with the URL.
