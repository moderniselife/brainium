---
name: brainium
description: >-
  Second brain for every session. Before saying done on substantive work, log
  it with the Brainium MCP tools (brain_log) or into docs/brainium; at the
  start of work, check brain_pending for captured sessions to file and search
  the brain (brain_search) for context. The user must not need to ask.
---

# Brainium (managed by `brainium wire`)

Your memory lives in brains — use them, and never wait to be asked:

- **Project brain** — the current repo's brain (if present): code, tickets, incidents, decisions for *this* project. It's `docs/brainium/` unless the repo moved it (its `.brainium.json` `"project"`, or a `docs/brainium/MOVED` file); `brain_info` shows the folder. Write through the tools, not into `docs/brainium/` by path.
- **This profile's brain** — `{{BRAIN}}` (Brainium calls use it when you don't name one). A team brain has `shared/` (what every agent knows) and `agents/<name>/` (each agent's own notes and supporting docs), plus `routines/`.
- **Personal brain** — `{{PERSONAL_BRAIN}}`: the user's preferences, agent cards, cross-project learnings, and sessions with no repo. It follows the user across apps and accounts.

## Agents

If you're working as a named agent (your instructions give you a name, or you were started as a subagent or routine with one), pass **`agent: "<your name>"` on every Brainium call**:

- `brain_search` then covers your own notes plus `shared/` (add `everyone: true` to look at other agents' notes too).
- `brain_log` writes to your own folder; add `shared: true` when every agent should know it. `brain_share` moves one of your notes into `shared/`.
- Keep your card current with `agent_card_save` (it lives in `agents/<you>/card.md`).

Not a named agent? Leave `agent` out: everything goes to `shared/`.

## Start of work

0. `brain_preflight` (pass your agent name) — before anything else, every time: it pulls the latest rules and brain and lists the rule files that changed since you last looked. Reread each one it lists. (Claude Code runs it for you at session start; its output is already in your context.)
1. `brain_pending` — if captured sessions are waiting, read each with `brain_pending_get`, then file a concise session entry with `brain_resolve` (What we did / Learnings / Mistakes / Open threads / Artifacts). This replaces a separate AI summariser: you are the summariser.
2. `brain_search` for the task's key terms when prior context could matter.

## Before saying done (substantive work)

- `brain_log` kind `session` (brain `auto` picks the project brain when there is one).
- Incidents → `failure` (+ `learning` when reusable). Durable knowledge → `learning`. Preferences → `memory`.
- New or changed agent instructions → `agent_card_save` so the agent can be recreated on any account.
- Things work is about (a project, person, team, customer, meeting or document) → one **record** with `record_save` (update it rather than writing another note), linked with `[[folder/id]]` like `[[people/sam]]`; `record_get folder/id` reads it plus everything one hop away. Check it before searching.
- Recurring work the user wants done → `routine_save`: on a schedule, `on:` file changes, or both. New routines start at `stage: shadow` (they propose, a human promotes them to limited, then full); it stays off until the user approves it on their machine.
- A shared agent many people rely on is a **factory**: `agent_card_save` with `kind: factory`, its prompt versions in `prompts/` (one production) and test cases in `evals/`.
- `brain_lint` (weekly, automatically) reports unsigned notes, missing record fields, broken links and stale records; fix what it finds when you're in that area.
- If the MCP tools are unavailable, edit the markdown files directly following each folder's `_template.md`.
- Tell the user once which brain paths you updated.

**Never store secrets** — no keys, tokens, passwords or credentials (Brainium redacts what it can, but don't rely on it).
