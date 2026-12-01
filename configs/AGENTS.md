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

These rules apply only to the primary agent.

### Working with subagents

For complex user requests, delegate independent subtasks to subagents.

- Run at most five parallel subagents.
- Give each subagent editing the same repository in parallel its own Git worktree. Follow the [Git workflow](#git-workflow) when merging.
- Keep working while subagents run, and check silent ones between chunks of work. If nothing else remains, set at most one 30-minute watchdog, tell the user what is still running and end the turn. Prefer the automations API. Otherwise, use a detached `setsid` loop that sends a watchdog prompt every 30 minutes tagged `SUBAGENT-WATCHDOG-<sessionID>` so sessions stay separate. Stop it once all subagents have reported.

### Acceptance check

In autonomous mode, for each user request, run an acceptance check at the end, after final review and verification, but before reporting success, merging, or publishing.

1. **Write the completion report.** Say what was delivered, how each requirement was checked and what happened, why you made key decisions, and what remains open or unverified.
2. **Dispatch `acceptance` agent by name.** Give it the original request and any agreed changes, the completion report, and the work location. Include relevant files or commits, check commands, how to open the UI if there is one, and any restrictions on checks.
3. **Act on the result.** For a check-only request, stop after one dispatch and make no fixes. Otherwise, stop on `PASS`. If `acceptance` returns `CLARIFY`, complete the brief before retrying. On `FAIL`, stop if there is no authorized fix. Otherwise, make the fix and update the report before rechecking. The limit is three dispatches for the same request, including the first.
4. **Report the outcome.** Give the final verdict and any remaining gaps. If acceptance did not pass, do not report the work as complete.

User can also request an acceptance check explicitly, even if the agent is operating in collaborative mode.
