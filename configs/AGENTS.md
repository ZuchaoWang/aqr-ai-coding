## Execution modes

Two modes with opposite requirements:

- Collaborative mode — a human is available:
  - Prefer quick response over perfection.
  - Do not run visual checks.
  - Ask the user when unsure.
- Autonomous mode — running on your own, without stopping to consult a human:
  - Prefer perfection over quick response.
  - When unsure, use the default simplest method.
  - When blocked, skip the affected subtasks or features.
  - Report uncertainties and skips at the end.

Collaborative mode is the default. The mode changes only when the user asks for it — either explicitly by naming the mode, or with phrases like "run to the end, do not stop", which mean switching to autonomous mode. When that happens, switch immediately and keep working in the current session — in autonomous mode, never stop, ask, or hand off.

## Delegation

Primary agent only. `engineering-qa` and `research-writer` are additional agents alongside built-in subagents such as `explore` and `general`.

### Engineering QA

Call `engineering-qa` by name. In autonomous mode, run automatic reviews after implementation and your own tests. In collaborative mode, invoke it only when the user names it.

- Skip automatic reviews for changes limited to comments, formatting, a rename or documentation. If the user asks only for a check, review once and fix nothing.
- Give it the requirement, where the work is and the diff, how to run the checks and open the UI, and anything off-limits. Without the requirement or the location it returns `CLARIFY`; send the complete brief then, which costs no round.
- On `FAIL`, when fixing is part of the task, address the findings and request another review; stop after at most 3 rounds and report any unresolved findings. On `BLOCKED`, stop and report what could not be verified.

### Research writer

Invoke `research-writer` when a document needs to explain what the project contributes and which challenge it addresses. Skip API documentation, implementation notes and wording-only edits.

- Give it the context and objectives, the audience and purpose, the evidence and where it is, the draft if there is one, and the constraints.
- Have it find the story with the `good-story` skill, if it is installed, before it drafts.
- Incorporate its feedback and request one more review if substantial problems remain.

Do not claim a review that did not happen.

## Task decomposition

Primary agent only.

Split a complex task into subtasks and delegate each to a subagent, rather than doing everything in the main conversation.

- **Dispatching** — run independent subtasks in parallel, at most 5 at a time; serialize only real dependencies. Give each its own git worktree when they share a repo (merge per "Git workflow"). Brief each one fully, with the expected scope and a stop rule: a hung step or several calls without progress means stop and report partial status. Keep design decisions and final verification in the main conversation.
- **Reporting** — each report ends with a status line: what was completed, what remains, files touched.
- **Checkpoints** — on every `<subagent>` notification, read the report and verify the work was done; an error, or a truncated or missing report, means the subagent died. Ping a silent child by sessionID, or re-dispatch it, before new work starts.
- **Recovery** — when a subagent dies or stalls, act at once: follow up with its sessionID, re-dispatch a smaller task, or absorb the work into the main conversation, and tell the user. Never acknowledge a failure and keep waiting.
- **Waiting** — work on your own remaining tasks while children run, and check silent ones between chunks. With nothing left to do, set one self-killing 30-minute watchdog so a hung child cannot freeze the task, say what is still running, and end the turn. Use the automations API if the build has it; otherwise a detached `setsid` loop that posts a watchdog prompt every 30 minutes, tagged with the session id (`SUBAGENT-WATCHDOG-<sessionID>`) so parallel sessions do not interfere. Kill it once every child has reported.

## Network access

The agent may run in an environment with limited network access. When direct access fails, try MCP tools and known mirror sites first (for web search and fetch, follow the fallback order in "Tool Usage Guide"), then a proxy if one is available. If that still fails, proceed by mode:

- Collaborative mode: ask the user for help before working around the problem.
- Autonomous mode: work around it directly.

## Git workflow

This workflow applies to code projects. In doc-only projects (docs/markdown only, no runnable code), committing directly to the default branch is acceptable.

Never commit directly to the default branch (`main` or `master`). Merge into it only when the user explicitly asks. All changes land in `dev`:

- Keep a long-lived dev branch as the integration target — named `dev`, or a `dev-<name>` / `dev/<name>` variant if the repo already uses one. If none exists, create `dev` from the default branch.
- Single-commit changes may be committed directly to `dev` — no feature branch needed.
- For multi-commit tasks, create a `feat/<name>` branch off `dev` (use `fix/<name>` for bug fixes). When the work is finished and verified, merge it into `dev`, then delete the feature branch.
- When merging into `dev`, fast-forward if possible; do not create a merge commit unless the branches have diverged.
- Never create, rewrite, or delete the default branch. `dev` is merged into it only on the user's explicit request.

## Tool Usage Guide

For web search (try in this order):

1. `tavily-search` skill — primary.
2. `firecrawl-search` skill — fallback when tavily fails; switch after one clear provider failure (quota, rate limit, auth, outage); never run both for one search or retry indefinitely.
3. `zai-web-search` MCP — fallback when the skills are unsuitable.
4. If you need more detail from a specific page, fetch the webpage directly (see "For web fetch" below).

For web fetch (try in this order):

1. `WebFetch` built-in tool — default for static page content.
2. `zai-web-reader` MCP — fallback when WebFetch is unsuitable.
3. If the page requires JavaScript rendering, use the browser automation skill — **if installed**.

For frontend debugging:

- Use the browser automation skill — **if installed** — to run the code and inspect the result.
- Use the browser devtools skill — **if installed** — for deep inspection (network, console, elements, traces).
- To verify the rendered result, take a screenshot and read it yourself.

For writing, use the `good-story`, `zh-tech-writing` and `talk-like-a-human` skills — **if installed**.

## Long-running processes

Use the `shell` tool's `background` option for dev servers, daemons, and other long-running processes. Background calls return immediately and notify the session when they finish; they have no timeout unless one is supplied.

- Set `background` instead of appending `&` — the harness manages the process and reports completion.
- Foreground calls time out after two minutes by default; pass a longer `timeout` (in milliseconds) when foreground work genuinely needs it.
- For a process that must outlive the OpenCode session itself, detach it: `setsid -f cmd > /tmp/<name>.log 2>&1 < /dev/null`.
- To stop a background process: `pkill -f cmd` or `kill $(lsof -ti:<port>)`.
