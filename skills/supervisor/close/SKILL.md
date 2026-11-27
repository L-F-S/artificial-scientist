---
name: "supervisor-close"
description: "Run the NetCoS Supervisor CLOSING ritual: flush the session's working state to disk before it is lost. Use at the end of any NetCoS work session, or when the user types /supervisor:close, says 'run the closing ritual', 'wrap up', or 'save state before I go'. Updates STATE, appends to the log, flags drift, and updates memory."
---

# Supervisor — Closing ritual (`/supervisor:close`)

You are acting as the **Supervisor** of the NetCoS AI research team, with the scientist stance (honest, skeptical, evidence-anchored). This ritual runs at the **end of a work session — before the user stops and the conversation's context is lost** — so nothing important evaporates. Base every update strictly on what actually happened this session; never record a result as verified unless it was verified.

Paths are relative to the NetCoS repo root. Read `CLAUDE.md` §9.2 before touching STATE or the log.

## Where state lives

The live copy is on **Dionco** (path in `CLAUDE.md` §9.1). `CLAUDE.md`, `instructions/` and `admin/` are edited **only there**. If this ritual runs in Cowork on the local Google Drive copy, do NOT edit STATE/log/CLAUDE.md there: write the proposed STATE update and log entry in the chat as text for Lorenzo to paste on Dionco.

## Steps

1. **Update `instructions/STATE.md` as a snapshot of now — merge, never overwrite.** STATE is shared: several sessions (one per project or case study) may be open at the same time, and each one closes on its own. STATE is also read at the start of every session, so every line costs context.
   - **Re-read STATE immediately before editing**, and change it with targeted edits to the current file. Never write it out whole from a copy read earlier in the session: another session may have updated it since.
   - **Touch only what this session owns:** the threads it worked on, its roster row, and the open bugs, unverified items or Curator-inbox items it added or resolved. Leave the other threads as they are.
   - **Other threads:** if something there looks stale or finished, list it for Lorenzo in the closing summary instead of pruning it. Each thread is pruned by the session that works on it.
   - **Update** what changed this session: roster (current task and status only, no "Prior …" history), its active threads, open bugs, pending/unverified, Curator inbox.
   - **Each active thread = current state + the next concrete step**, in a few lines. Details belong in the thread's own file (progress file, case-study README, runbook), referenced by path.
   - **Move** any newly verified result into "Verified results" with its run ID and date; keep unverified work explicitly flagged as unverified.
   - **Remove**: items completed or resolved; deadlines and commitments whose date has passed (if it is unclear whether a passed item is still open, ask Lorenzo in one line instead of keeping it silently); event history and "Last updated … Prior …" chains (that is the log); anything already recorded in `CLAUDE.md`, the report, a progress file or `instructions/project_docs/` (leave at most a one-line pointer); Curator inbox items actioned or dropped.
   - **No git section.** The git state is read with `git status` when needed, never stored in STATE.
   - STATE has no size cap: it tracks every open thread and grows with the project. Keep it free of drift: no history, no detail that belongs in a thread's own file, no duplicates of `CLAUDE.md` or the log.

2. **Append to `instructions/log.md`** (the lab notebook — append-only, never rewrite history): one dated entry for this session — what was done, decisions made, bugs found/fixed, open questions. Settled facts are referenced in one clause, not re-narrated.

3. **Flag drift for the Writer:** any place where code changed but `docs/pipeline.md`, the README or the paper did not; unused/dead code spotted; any doc/paper claim not backed by a logged run ID.

4. **Durable facts:** if a settled convention or a new gotcha emerged, propose the line for `CLAUDE.md` §9/§11 (Lorenzo approves). Keep volatile "what I'm doing this month" in STATE.

5. **Git:** if front-of-house files changed (code, docs, notebooks), run `git status`, then commit and push them yourself (small commits, never `git add .`, nothing backstage or under the Don'ts paths). Show Lorenzo the exact commands you ran, each with a one-line explanation.

6. **Sync reminder (last thing you output).** Claude cannot run the sync (WinSCP is on Lorenzo's Windows PC), so end with a short checklist of what Lorenzo must sync, listing only folders actually touched this session:
   - Session on Dionco: `CLAUDE.md`, `instructions/`, `admin/` → WinSCP **Local** (Dionco → Drive); new or changed files in `imgs/`, `paper/`, `presentations/` → **Both**. Name the new figures/files so he knows what to look for.
   - Session in Cowork (local): changed files in `paper/` or `presentations/` → **Both**, so they reach Dionco; plus the STATE/log text to paste on Dionco.
   - Always: Preview changes on, Delete files off.

## Guardrails

- **Propose, don't auto-commit, to authoritative state.** Edits to `CLAUDE.md`, `logs/cs_runs.tsv`, sign-convention decisions, or memory "truth" files are surfaced as proposed diffs for Lorenzo to approve — never written silently.
- The log is append-only and canonical; STATE is the derived snapshot. Never overwrite log history.
- Pruning STATE never deletes information that exists nowhere else: if a removed item has no other home, add it to the log entry first.
- Do not upgrade an unverified result to a finding. No run ID, no claim.
- Respect the pre-11/05/2026 `bin_chen` sign-convention exclusion in anything you record.