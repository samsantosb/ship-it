# Autonomy contract (automode)

Shared core — the rules that make fleet/VM/headless runs viable. The automode skills (`do-task`, `watch-pr`, `chaos-engineering`, `watch-health`) load this directly.

Invocation covers the requested flow within guardrails and existing permissions. Skip routine confirmations. Any required approval, safety conflict or unavailable mandatory capability takes precedence over the happy path and triggers parking. A competing claim ends the run without mutating that card.

## Park protocol

Every escalation follows it — an unattended run must never hang on a question nobody will answer:

1. **Persist** a minimal sanitized checkpoint (target, verified progress, blocker, next step). Mark only a safely writable, verified card. If ownership, permissions or the destination are uncertain, keep state private. Parking itself never triggers a push.
2. **Notify** through the authorized Notifier (otherwise use chat and record that no async alert was sent): the specific question, the concrete options, and the exact resume command (`/do-task tasks/TASK-007.md` — or the equivalent invocation of whatever harness is running; the human reading the notification must be able to paste it).
3. **Exit cleanly** with the resolution trace. **Parking is a successful outcome, not a failure** — the handoff says "parked: <reason>", not "error".

**Park markers**: Mode B → swap the state label to `needs-human` (pr-flow's role map); Mode C → frontmatter `parked: "<reason>"` (status unchanged); Mode A → a comment + the platform's blocked state if mapped. Record the prior state before parking and restore it on authorized resume. **No automode run ever picks up a parked card** — only a human answer (or an explicit rerun by the user) unparks it, and unparking clears the marker.

Rerunning a skill on the same target **resumes** from persisted state — reruns are idempotent continuations, never duplications.

## Fleet topology requirements (multiple agents on sibling cards)

- Use separate worktrees for code changes. Fleets need a **shared coordination substrate**: a tracker with shared state (Mode A/B — the tracker is the substrate) or a shared `tasks/` directory (Mode C on a common filesystem with atomic locking). **Mode C across isolated per-VM clones cannot coordinate through git alone** — pickups would silently duplicate work with no reconciliation point; that topology is single-agent only, and skills should say so if they detect it being attempted.
- Fleets need a **real async Notifier**. With `chat`, a park notification is text in a terminal nobody watches — the run exits cleanly but the card is stuck and nothing pages anyone ("hanging by proxy"). `/groundwork` warns when unattended use is intended and the notifier resolved to `chat`.
