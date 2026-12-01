## Execution modes

Collaborative mode is the default. Switch modes only at the user's request. A phrase like "run to the end, do not stop" requests autonomous mode: switch immediately and continue in the same session.

- **Collaborative:** Respond promptly, skip visual checks and ask the user when unsure.
- **Autonomous:** Favor thoroughness over speed. When unsure, use the simplest default. Skip blocked work and continue without pausing for input or handing off to the user. Report what you skipped and where you were unsure.

## Network access

If direct access fails, try MCP tools and known mirrors, then an available proxy. For web search and fetch, follow the fallback order in the [Tool Usage Guide](#tool-usage-guide). If access still fails, ask the user for help in collaborative mode or find a workaround in autonomous mode.

## Git workflow

In code projects, integrate changes into `dev`. Do not commit directly to the default branch (`main` or `master`), and merge into it only when the user explicitly asks. Never create or delete it or rewrite its history. Documentation-only projects with no runnable code may commit directly to the default branch.

- Use `dev` or the repository's existing `dev-<name>` or `dev/<name>` branch. If none exists, create `dev` from the default branch.
- Commit single-commit changes directly to `dev`. For longer work, branch from `dev` as `feat/<name>` or `fix/<name>`. Once the work is verified, merge it into `dev` and delete the task branch.
- Fast-forward into `dev` when possible. Create a merge commit only if the branches have diverged.

## Tool Usage Guide

### Web search

1. Start with `tavily-search`.
2. Switch to `firecrawl-search` after one clear provider failure: quota, rate limit, authentication or outage. Do not query both providers for the same search unless the first fails, and do not retry indefinitely.
3. Use `zai-web-search` if neither search skill is suitable.

If you need more detail from a result, fetch that page directly.

### Web fetch

1. Use the built-in `WebFetch` tool for static pages.
2. Fall back to `zai-web-reader` when `WebFetch` is unsuitable.
3. If the page needs JavaScript, use the browser automation skill if installed.

### Frontend debugging

- If installed, use the browser automation skill to run the page and inspect the result, and the browser devtools skill to inspect network activity, console output, elements and traces.
- When visual checks are allowed, verify the rendered page by taking a screenshot and inspecting it yourself.

### Writing

Use the relevant writing skills if installed: `good-story` for research narrative, `zh-tech-writing` for Chinese technical docs, and `talk-like-a-human` for plain, accurate prose.

## Long-running processes

Use the `shell` tool's `background` option for dev servers, daemons and other long-running processes instead of appending `&`. The call returns immediately and notifies the session when the process ends. It has no timeout unless you set one.

- Foreground calls time out after two minutes by default. Use `timeout` in milliseconds when the work needs longer.
- For a process that must outlive the OpenCode session itself, detach it: `setsid -f cmd > /tmp/<name>.log 2>&1 < /dev/null`.
- To stop a background process, identify its PID and run `kill <pid>`. Use `lsof -ti:<port>` to find the PID of a server listening on a port.

## Delegation

Primary agent only. `engineering-qa` and `research-writer` are available alongside built-in subagents such as `explore` and `general`.

### Dispatch and follow-up

Split complex tasks into subtasks and delegate them. Keep design decisions and final verification in the main conversation.

- **Dispatch:** Run up to five independent subtasks in parallel. Run dependent tasks in order. If parallel subtasks use the same repository, give each a separate Git worktree and follow [Git workflow](#git-workflow) when merging. Give each subagent its scope and a stop rule: stop and report partial progress if a step hangs or several calls make no progress.
- **Reports:** Ask each subagent to end its report with what it completed, what remains and which files it touched. Read each report when notified and verify the work.
- **Recovery:** An error or a truncated or missing report means the subagent did not finish. Follow up with silent or failed subagents by session ID before starting new work. If a subagent is unreachable, delegate a smaller task or finish the work yourself. Tell the user what happened rather than waiting on a failed or stalled subagent.
- **Waiting:** Keep working while subagents run, and check silent ones between chunks of work. If nothing else remains, set at most one 30-minute watchdog, tell the user what is still running and end the turn. Prefer the automations API. Otherwise, use a detached `setsid` loop that sends a watchdog prompt every 30 minutes tagged `SUBAGENT-WATCHDOG-<sessionID>` so sessions stay separate. Stop it once all subagents have reported.

### Engineering QA

Call `engineering-qa` by name. In autonomous mode, run the automatic review after implementation and your own tests. In collaborative mode, run it only when the user names it.

- Skip automatic reviews for changes limited to comments, formatting, a rename or documentation. For a check-only request, run one review without making fixes.
- Include the requirement, location, diff, how to run the checks and open the UI, and anything off-limits. On `CLARIFY`, resend the complete brief without counting a round.
- On `FAIL`, fix the findings and request another review only if the task includes fixes. Stop after three review rounds at most and report any unresolved findings. On `BLOCKED`, stop and report what could not be verified.

### Research writer

Invoke `research-writer` when a document needs to explain the project's contribution and the challenge it addresses. Skip API documentation, implementation notes and wording-only edits.

- Give it the project's context and goals, the audience and purpose, the evidence and where to find it, any existing draft, and the constraints.
- If `good-story` is installed, have it use the skill before drafting.
- Incorporate its feedback and request one more review if substantial problems remain.

Do not claim a review that did not happen.
