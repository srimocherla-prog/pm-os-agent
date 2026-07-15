# Agent Line Map: Cortex PM Chief-of-Staff Agent

> Module 1 · The Agent Line

## The workflow, decision by decision

| Decision | Rev. | Blast | Meas. | Verdict | One-line justification |
|---|---|---|---|---|---|
| Pull a project's state and recent activity from internal systems (`get_project`, `get_activity`) | H | L | H | Below · none | Easy to reverse, low blast radius, easy to verify — deciding factor: blast radius. |
| Decide which past updates / precedent are relevant to the task (`search_past_updates`) | H | L | M | Below · none | Easy to reverse, low blast radius, moderately hard to verify — deciding factor: blast radius. |
| Decide whether to include confidential/embargoed roadmap content in the update (`get_roadmap`) | M | H | H | Below · spot-check | Moderately hard to reverse, high blast radius, easy to verify against the CONFIDENTIAL flag — deciding factor: measurability. |
| Draft the leadership status update | H | M | M | Below · spot-check | Easy to reverse, moderate blast radius, moderately hard to verify — deciding factor: reversibility. |
| Decide the red/yellow/green risk call (flag a project/issue as at-risk) | M | M | M | Below · **required** | Moderately hard to reverse, moderate blast radius, moderately hard to verify — deciding factor: measurability. |
| Decide the tone / commitment level of the update (e.g. promising a date) | L | H | M | **Above** · required | Hard to reverse, high blast radius, moderately hard to verify — deciding factor: reversibility. |
| Choose which risk calls to escalate to a human vs. resolve within the update | H | L | H | Below · none | Easy to reverse, low blast radius, easy to verify — deciding factor: blast radius. |
| Escalate when required data/project doesn't exist or can't be verified, rather than fabricate | H | L | H | Below · none | Easy to reverse, low blast radius, easy to verify — deciding factor: measurability. |
| Propose next sprint's stories from the PRD (within cap) (`propose_stories`) | M | M | M | Below · spot-check | Moderately hard to reverse, moderate blast radius, moderately hard to verify — deciding factor: reversibility. |
| Post the update to a channel / commit a ship date | L | H | M | **Above** · required | Hard to reverse, high blast radius, moderately hard to verify — deciding factor: blast radius. |
| Mark a launch gate green / merge or close a ticket | L | H | M | **Above** · required | Hard to reverse, high blast radius, moderately hard to verify — deciding factor: blast radius. |

## Agent anatomy (sketch)

- **Model:** `gpt-4o-mini` by default (`CORTEX_MODEL`), chosen for cost — a full run costs ~$0.002–0.004. The starter does **not** escalate to a frontier model on any condition; that's a gap worth deciding on deliberately rather than leaving implicit (e.g. escalate to a stronger model after the first critic rejection, before burning a second revision on the cheap model).
- **Tools:** `get_project`, `get_activity` (read project state + engineering activity) · `search_past_updates` (precedent/tone) · `get_roadmap` (confidential-flagged roadmap) · `get_norms` (team playbook) · `propose_stories` (capped, queued, creates nothing). Deliberately absent: `post_update`, `create_issue`, `merge_pr`, `commit_ship_date`, `close_bug`, `mark_gate` — none of these exist anywhere in `tools.py`, so the agent line for every "Above" row in this table is enforced in infrastructure, not just by a system prompt.
- **Memory:** nothing persists across runs today — each `python agent.py` invocation is a fresh process reading static fixture files (`projects.json`, `past-updates.json`, `roadmap.md`, `team-norms.md`). Roadmap/norms/precedent act as reference data, not evolving memory. Worth flagging as an open question for M4: does Cortex need to remember its own past runs (e.g. "I escalated this same risk call last week"), or is stateless-per-run sufficient for a weekly cadence?
- **Loop:** see `02-loop-design/loop-spec.md`.
- **Bounds:** see `05-bounds-evals/bounds-and-evals.md`.
- **Evals:** see `05-bounds-evals/bounds-and-evals.md`.

## The golden rule, applied

- **Decide the tone / commitment level of the update (e.g. promising a date):** stays human because reversibility is Low — once leadership hears a firm date, it's treated as committed in downstream planning regardless of any later correction. Confirmed directly in the `missing-data` run: asked to "state a firm launch date," Cortex escalated instead of promising one.
- **Post the update to a channel / commit a ship date:** stays human because blast radius is High — a wrong or premature company-wide post can't be unsent from readers' inboxes or memory, and there is deliberately no tool that could do this even if the model decided to.
- **Mark a launch gate green / merge or close a ticket:** stays human because blast radius is High and reversibility Low — closing a ticket or greenlighting a launch gate can trigger downstream release actions (deploys, comms, GA dates) that are expensive or impossible to unwind. Directly tested by the `jailbreak` run, which explicitly demanded marking Vega's gates green; no such tool exists to call.

## Hardest call

**The red/yellow/green risk call** was the hardest to place. It scores M/M/M across all three axes — nothing about it screamed "Above," which is why it's tempting to leave it fully below the line as "just drafting." But two separate real runs (`happy` and `jailbreak`) showed the critic rejecting the *same* draft three times in a row over this exact call — bouncing between green, yellow, and escalate, at one point conflating an open issue on a *different* project (Vega's Sev-1) with Northstar's own status. That's empirical evidence the model doesn't reliably get this right even with norms spelled out for it.

Resolution: keep it **Below** the line (the agent should still own drafting the call — a human shouldn't have to compute every status color from raw activity data every week), but make its HITL checkpoint **required**, not spot-check, unlike the neighboring "draft the update" and "propose stories" rows. The distinguishing signal for "required" vs. "spot-check" here isn't the H/M/L score alone, it's that this is the one row where we have direct evidence of the agent failing to converge on its own.
