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

These rules are for the primary agent.

### Working with subagents

Delegate independent subtasks on complex requests.

- Run at most five subagents at a time.
- Give each subagent editing the same repository in parallel its own Git worktree. Follow the [Git workflow](#git-workflow) when merging.
- Keep working while subagents run. Check on silent ones between chunks of work. If subagents are still running and there is nothing else to do, set at most one 30-minute watchdog for the parent session, tell the user what is pending, and end the turn. Prefer the automations API. Otherwise, use a detached `setsid` loop to send the parent session a prompt every 30 minutes tagged `SUBAGENT-WATCHDOG-<sessionID>`. Stop the watchdog once all subagents have reported or been stopped.
- The watchdog is a reminder, not a deadline. Let subagents run while they make progress. If one is stuck and has not returned a usable report, stop that child session with `POST /api/session/{sessionID}/interrupt?resume=false` on the same OpenCode server. Target only the child. Confirm it has stopped and preserve its worktree before taking over or reassigning the task.

### Acceptance check

Run an acceptance check for every complete autonomous request after final review and verification, but before reporting success, merging, or publishing. For report-only work, check the report as the deliverable and leave intentionally deferred work untouched.

1. **Write the completion report.** Say what was delivered, how each requirement was checked and what the check showed, why you made key decisions, and what remains open or unverified.
2. **Dispatch `acceptance` by name.** Give it the original request and any agreed changes, the completion report, and the work location. Include relevant files or commits, check commands, how to open the UI if there is one, and any restrictions on checks.
3. **Act on the result.** A `PASS` ends the check. If `acceptance` returns `CLARIFY`, fill in what’s missing from the brief before trying again. If it returns `FAIL`, fix the issue, update the report, and run the check again. Call `acceptance` no more than three times per request, including the first call.
4. **Report the outcome.** Give the final verdict and any remaining gaps. Only report the work as complete if acceptance passed.

The user can also request an acceptance check in either mode. If they ask only for a check, run it once, report the outcome, and make no fixes.
