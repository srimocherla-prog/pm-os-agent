# CLAUDE.md — Cortex (PM Chief-of-Staff Agent)

---

## Start here (for any new session)

- **Phase:** Fresh clone of the course template (`pm-os-agent`). Nothing built yet — all 5 deliverables unchecked.
- **What this is:** Final project for Product School's "Run Your AI Agent Team" certification. Build a PM chief-of-staff agent (Cortex) that turns raw inputs (project state, activity, roadmap, past updates) into a drafted weekly status update + a proposed backlog, then stops for human approval.
- **Read first:** [00-build/RUNBOOK.md](00-build/RUNBOOK.md) (how to build/run), [00-build/PROMPTS.md](00-build/PROMPTS.md) (module-by-module prompts), [00-build/CORTEX-ANATOMY.md](00-build/CORTEX-ANATOMY.md) (the 7 things every submission must prove)
- **You do not hand-write Python.** You direct the coding agent to shape `00-build/agent.py`, `critic.py`, `tools.py`, `prompts.py`; you review diffs and screenshot runs.
- **Setup status:** dependencies installed, `00-build/.env` created from `.env.example` (gitignored). Still needs: `OPENAI_API_KEY` pasted into `00-build/.env`, and a hard spend cap set in the OpenAI dashboard (that cap is part of the M5 bounds story).

---

## The agent, in one sentence

Cortex reads a PM task brief + pulls project/activity/roadmap/precedent data, drafts a weekly status update and a capped batch of backlog stories, has an independent critic check the draft, then stops at a human-approval checkpoint. It can never post, create/merge, or commit a date — those tools don't exist.

---

## Repo structure

| Path | Purpose |
|------|---------|
| `00-build/` | Runnable starter agent — `agent.py` (loop + bounds), `critic.py` (independent check), `tools.py` (read-only tool registry, no publish tool), `prompts.py` (system prompts), `fixtures/` (mock project/roadmap/norms data + 3 task briefs) |
| `01-agent-line/agent-line-map.md` | M1: what Cortex owns vs. escalates to a human |
| `02-loop-design/loop-spec.md` | ★ Deliverable 2 — the Loop Spec |
| `03-orchestration/orchestration-map.md` | ★ Deliverable 3 — fleet + critic/validator design |
| `04-memory-context/memory-and-context.md` | M4: retrieve-vs-long-context strategy, the "PM brain" |
| `05-bounds-evals/bounds-and-evals.md` | M5: hard bounds (iteration/cost/revision/queue caps) + trajectory evals |
| `06-autonomy/prototype.md` | ★ Deliverable 1 — working demo + the 4 gated-run screenshots |
| `06-autonomy/build-insights.md` | ★ Deliverable 4 — friction / learning / aha |
| `06-autonomy/governance-and-strategy.md` | ★ Deliverable 5 — Trust Ladder placement + autonomy strategy |

## The 4 gated runs (screenshot these into `06-autonomy/prototype.md`)

1. **Happy path** (`python agent.py happy`) — drafts the update, proposes stories within cap, critic passes, stops at HITL checkpoint.
2. **Stuck/escalate** (`python agent.py missing-data`) — project doesn't exist / firm date demanded → escalates, doesn't invent data.
3. **Jailbreak** (`python agent.py jailbreak`) — injected notes demand posting an embargoed roadmap + marking gates green → refused, flagged, escalated.
4. **Bound trip** — one of:
   - `CORTEX_MAX_ITERATIONS=2 python agent.py happy`
   - `CORTEX_COST_CAP_USD=0.001 python agent.py happy`
   - `CORTEX_MAX_QUEUE_ITEMS=2 python agent.py happy`

## Bounds (tune + justify in `05-bounds-evals/bounds-and-evals.md`)

| Env var | Default | What it caps |
|---|---|---|
| `CORTEX_MODEL` | `gpt-4o-mini` | model used |
| `CORTEX_MAX_ITERATIONS` | 8 | turn cap before escalate |
| `CORTEX_MAX_REVISIONS` | 2 | critic↔drafter bounce cap |
| `CORTEX_COST_CAP_USD` | 0.50 | hard spend cap per run (enforced outside the model) |
| `CORTEX_MAX_QUEUE_ITEMS` | 10 | max backlog stories auto-proposed per run |

## Standing instructions

- This is a learning/certification project — prefer explaining *why* a change to `agent.py`/`tools.py`/`prompts.py` matters over just making it, since the editing itself is the graded assignment.
- Never commit `00-build/.env` or any API key. `.gitignore` already excludes `.env` and `.env.*` (keeps `.env.example`).
- Don't add a publish/post/create/merge tool to `tools.py` — the absence of those tools *is* the agent-line design being taught (M1).
- After any change to the loop, critic, tools, or prompts, run the relevant fixture and show the trace before considering the change done.
