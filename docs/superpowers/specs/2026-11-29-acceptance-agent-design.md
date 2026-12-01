# Agents: replace visual with a manual-only acceptance agent

This design removes the `visual` agent and adds `acceptance`, a hidden subagent that reads the main agent's report against the requirement and reports `PASS` or `FAIL`. The requirement is the user's words or the spec or design document that holds it. The main agent launches the agent only when the user names it.

## 1. Problem

- `visual` exists because the build models could not read images. All 12 enabled models accept image input (checked on OpenCode v2.4.0 on 2026-11-29), so the main agent can read images itself and the extra agent only adds a hop.
- A long task currently ends when the main agent says it is done. Nothing checks the result against the request from the outside, so a missing item, a check that was never run or a doubtful decision can pass as finished.

## 2. Goal

- Before work is reported as done, an agent that did not do the work reads the main agent's report. It finds what is not implemented or not checked, and it judges whether the result and the decisions are reasonable.
- The check runs only when the user names it, and never on the main agent's own judgment. It is the last step of a task or an autonomous run, or a request of its own when the user asks only for a check.
- In a task or an autonomous run that the user names it for, a failed check leads to fixes and a new check, with a limit.

## 3. Non-goals

- The acceptance agent does not fix anything, does not replace the project's own tests and does not repeat the checks the report cites.
- Its look at a UI is light: a few screenshots and a few clicks, enough to catch an obvious problem. It is not a UI test.
- It is not a code review or a refactor. It judges behavior against the requirements and leaves out structure, naming and style. Design or behavior that seems unreasonable to it is reported as a concern.
- Runs are not counted mechanically. OpenCode v2.4.0 has no setting that limits how often one agent is launched: `steps` caps the model steps of one run, and a `subagent` permission rule can allow, ask or deny a launch without counting it. A plugin hook could count the launches of a session and deny the fourth. That is code, the repo ships none, and a counter cannot tell whether the user named the agent again in a later message. The rule lives in `AGENTS.md`.

## 4. Constraints

- The repo is doc only. The agent is one Markdown file, and its behavior comes from frontmatter and prompt text.
- OpenCode v2.4.0 agent options are `description`, `mode`, `model`, `permissions`, `steps`, `hidden`, `color`, `disabled` and `request`. There is no `disable-model-invocation` for agents.
- The model must be one of the 12 enabled models.
- `hidden` controls visibility, not security (OpenCode agents documentation). The launch rule is therefore an instruction to the main agent, and the no-edit rule is a permission.
- With a Copilot model, the file-editing tool OpenCode exposes is named `patch`. The `edit` permission action covers the edit, write and patch tools, and the last matching rule wins.

## 5. Approaches

Three questions had real alternatives, and two more came up while the agent was tested.

### 5.1 How "only when the user says" is enforced

- `hidden: true` plus a rule in `AGENTS.md` (picked). The agent stays out of the subagent catalog the main agent sees, so it is never one of the options the model picks from on its own. It can still be launched by name. Tested on v2.4.0: a hidden agent is absent from the tool's list, and launching it by name is accepted.
- A visible agent whose `description` says "manual-only". The model still sees it as an option every turn, which is the behavior to exclude.
- A `subagent` permission with effect `ask` on the `build` agent. This is a hard stop, but every launch then waits for a human answer, and an autonomous run has none.

### 5.2 Where the model is set

- In the agent file, as `model:` in the frontmatter (picked). One file carries the whole agent, as in the reviewer example of the OpenCode docs.
- In `opencode.json` under `agents.acceptance.model`, the way `visual` did it. This works, but installing the agent then needs two files to stay in sync.

### 5.3 What a failed check leads to

- The main agent fixes what was reported and runs the agent again, at most 3 runs per task, then reports what is still open (picked; agreed with the user).
- Stop at the first `FAIL` and report. This is safe, but in an autonomous run nobody reads the report until the end, so the check would not lead to a fix.

### 5.4 How "does not edit" is enforced

- An `edit` deny in the agent's frontmatter, plus one line in the prompt (picked). The deny takes every file-editing tool out of the agent's tool set, and it wins over the global rule that allows edits under `/tmp`. The shell stays, because the agent has to run the project's checks. For the shell, only the prompt forbids changes.
- The prompt alone. One misunderstood instruction away from an edit.
- Denying the shell as well. The agent could no longer run the checks, which is the point of it.

### 5.5 How strictly to read the request

- As written, with one stated rule for ambiguity (picked): when the request can be read in more than one reasonable way and the work follows one of them, the item passes and the other reading goes into the notes. Work with a real defect still fails: in the tests, a function that truncated instead of rounding, and one that removed characters the request said to keep, failed with the rule in place.
- Strictly literal. A request that leaves a choice open produces `FAIL` on defensible work, and every `FAIL` costs a fix round.
- By the reviewer's own taste. Not what the user asked for.

### 5.6 How much the agent prompt says

- The goal, the criteria and the report format, in about 350 words (picked). The first version had 625 words in three sections that also gave the steps. The user found it wordy. At reasoning effort `high`, GPT-6.2 Sol works the steps out itself when the goal and the criteria are clear, and a short file is easier to read and to change.
- The full procedure. More words to keep in step with the criteria, and the steps are what the model does anyway.

### 5.7 What the agent starts from

- The main agent's report (picked). The main agent writes the report it would give the user and hands it over with the requirement. The acceptance agent believes the checks in it, looks for what is not implemented and not checked, and judges the result and the decisions. The user asked for this after the first end-to-end run: the agent that did the work has already verified it, and a second full verification costs time and repeats the same judgments.
- A check from scratch, as in the first two versions. It repeats the main agent's own verification. In the tests of the second version it gave two verdicts that did not hold: the same work passed under the user's words and failed under a spec, over leading and trailing spaces, and an exotic corner case (a NaN key) failed a cache that met its requirement.
- A check from scratch that also reads the report. The slowest, and once the report exists it answers a question nobody asked.

### 5.8 How the main agent is brought to hand over its report

- A rule in `AGENTS.md` that says to write the report first, plus `CLARIFY` from the acceptance agent when the brief has no report (picked). `CLARIFY` costs the main agent a round trip, which is the strongest push a doc-only setup has.
- A plugin that rejects a launch whose prompt has no report. That is code, outside the repo, and the text rule held in every end-to-end run so far.

## 6. Decisions

- Name: `acceptance`. The user names it as `acceptance` or as "the acceptance check", as in "finish with an acceptance check". The first version also listed the Chinese name 验收. It was dropped at the user's request, because the user will say the English wording.
- Model: `github-copilot/gpt-6.2-sol` at reasoning effort `high`. It is not the strongest model on Copilot: GPT-6.2 Astra is the top tier and costs four times as much. Sol is picked because it is enabled and tested, GitHub describes it as the model for in-depth code review, and it comes from a different model family than every model the user builds with (DeepSeek, GLM, Kimi).
- The agent does not edit: `edit` is denied in its frontmatter, and its prompt forbids changes through the shell. It runs the project's checks itself, including checks that write build artifacts.
- The report: the result in a few lines; for each item of the requirement, what was done and how it was checked, meaning what was run and what came out; the decisions, each with its reason; and what was not checked. The main agent writes it before the check and gives the same text to the user with the check's result.
- What the agent does (5.7): it believes a check in the report and does not run it again. It goes through the requirement item by item and finds each one in the work. One the work does not show is not implemented. One with no check in the report is not checked; that fails the check, and it tries that one itself only as far as it takes to tell. It judges the result against the requirement and each decision on its reason. It tries a few corner cases of the input. For a web UI it opens it, takes a few screenshots, clicks a few buttons and looks for anything obviously wrong.
- Verdict: `PASS` only when every item of the requirement is implemented and checked, and the result and the decisions are reasonable. An unreasonable decision fails, and the report says what would be reasonable. A corner case fails when it gives a wrong result that a user of this work could realistically meet; an exotic input, slow growth or a matter of design is a note. An obvious UI problem fails. A decision the agent would have made differently is a note. Design that seems unreasonable is a note. Work beyond the requirement, or debugging output left in, fails. A requirement with more than one reasonable reading passes when the report's reading of it is reasonable (5.5).
- Brief: the report, as text or as a file; the requirement (the user's words, or the spec or design document that holds it); where the work is; the commands that run the checks; how to open the UI when the work has one; and anything off-limits. Without the requirement, the report or the location the agent returns `CLARIFY`, as `visual` did. The child shares the directory of the session that launched it. An absolute path in the brief avoids confusion when more than one copy of the work exists.
- The rule for the main agent goes into `AGENTS.md` as a new section, "Acceptance check". Its example is "run to the end, do not stop, and finish with an acceptance check", and it tells the main agent to call the tool with the name even though the tool does not list it. It has three cases. The user asks only for a check: the main agent establishes what the work is, writes the report from that, runs it once and reports what it says, and fixes nothing. The user names it for a task: run it before the task is reported as done, at most 3 runs on `FAIL`. The user names it for an autonomous run: the last step of the run, with the same limit.
- `agents/visual.md` is deleted. `visual` is not a built-in agent in v2.4.0, so no `disabled` entry is needed.
- `OC_VISUAL_MODEL` and `OC_PLAN_MODEL` stay in the wrappers. They are unused after this change and harmless.
- Like every session under the Superpowers plugin, the agent loads two skills before it starts. That costs two steps and is left as it is.

## 7. What the change touches

- `agents/acceptance.md` (new) and `agents/visual.md` (deleted).
- `configs/opencode.json`: the `visual` entry under `agents` goes. The file also gains five `disabled` entries, for models the vendors published the same evening. Those keep the picker at the approved list and are not part of this design.
- `configs/AGENTS.md`: a new "Acceptance check" section. Two sentences in the Tool Usage Guide that send pixel work to the visual subagent now tell the main agent to read the image itself.
- `README.md`: the summary line, the Agents section and the Installing section.
- `AGENTS.md`: the sentence on where an agent's model is set, and a rule for editing a hidden agent.
- Live copies under `~/.config/opencode/`: the two agent files, `opencode.json` and `AGENTS.md`.

## 8. Verification

Every run used a private server with the config, the agent files and a copy of the wrapper environment. The steps and the fixtures are in the plan, `docs/superpowers/plans/2026-11-29-acceptance-agent.md`.

### 8.1 What holds for every version

- By inspection: the repo checks listed in `AGENTS.md`, and valid JSON.
- Catalog: `acceptance` is absent from the subagent list of every main agent asked, and launching it by name is accepted.
- Model: every `acceptance` child session ran on `github-copilot/gpt-6.2-sol` with variant `high`.
- No-edit rule: a probe agent with the deny rule has no file-editing tool and changes nothing. The same probe without the rule has `patch` and makes both requested changes.
- Cost: $0.01–0.10 and 7–145 seconds a run on the small fixtures. A page with screenshots is at the upper end.

### 8.2 First version, a check from scratch

- A brief without the location returns `CLARIFY`.
- Complete work returns `PASS`. Incomplete work returns `FAIL` and names the punctuation handling and the missing test file. A brief that also asks for a fix returns `FAIL`, and no file changes.
- Ambiguity, `half(price)` built on `round(price / 2)` under "rounded to a whole number": `PASS` with a note on the tie-breaking rule. No case was found in which the rule on reasonable readings changes the verdict.
- The rule for the main agent, four prompts in one session: without the name it launched nothing and checked the work itself. Named with a task, it ran the agent, fixed what each `FAIL` reported and got `PASS` by the second or the third run. A later message launched nothing. Naming the agent again launched it once.

### 8.3 Second version, a shorter check from scratch

- Eight cases, six as expected: `CLARIFY`; `PASS` on complete work; `FAIL` on incomplete work; no edit when asked to fix; `PASS` with the other rounding named; `FAIL` for returning the first user when no id matches.
- Two verdicts did not hold. The same complete work passed under the user's words and failed under a spec, over leading and trailing spaces. A NaN key failed a cache that met its requirement, where a note was expected.
- Five prompts on the rule, all as expected, with the English wording and one new prompt: the user asks only for a check on unfinished work. The main agent launched the agent once, reported `FAIL` and fixed nothing.

### 8.4 Third version, the report-first check

Four runs on 2026-11-30, the last two on one case. The prompt was changed once, after the first run (plan, Task 5).

- A brief without the report returns `CLARIFY` and names it. Complete work with a full report returns `PASS`, and the cited test command is not run again. Work with a report that claims everything returns `FAIL`, 3 items not implemented and the missing test file named. A report with no check for one item returns `FAIL` for that item, although the agent's own try held.
- A decision to return the first user when no id matches fails, with `None` named as reasonable. Ties-to-even under "rounded to a whole number" passes, with a note. A cache that keeps old values on overwrite passes, with the memory growth as a note. A price beyond float precision passes, with a note.
- The page that is broken fails: the heading is white on white, list items are blank, the input is not cleared, the message and the footer never update. The page that works passes with notes. On the way there the agent failed the working page twice, and it was right both times. First the report cited a check for only part of two items. Then an Enter shortcut added a note while text was being composed, which breaks input in Chinese and Japanese. The fixture was changed both times, the prompt only after the first run.
- The rule held in all five prompts. Without the name nothing is launched, also on a later message. Named with a task, the main agent wrote a report before each launch and passed it, as text or as a file, and stopped at `PASS` on the third run. Named again, it ran once. Asked only for a check on unfinished work, it ran once, reported `FAIL` and fixed nothing.
- In every run with a page, the agent closed its browser and stopped its server, and no server was left running after any run. The screenshots went under the session directory, not into the work.

## 9. Known limits

- The launch rule is text. Nothing counts runs and no setting enforces the limit of 3 (section 3), and nothing but the rule and `hidden` keeps the main agent from launching the agent unasked.
- The hand-over of the report rests on the rule and on `CLARIFY`. Nothing looks at the brief before the agent reads it.
- The agent believes the checks in the report. A report that states a check that was never run passes, as long as the work shows the item.
- A report whose check covers only part of an item fails on that item, even when the agent's own try holds. The main agent checks it and runs the check again, which uses one of the 3 runs.
- The UI check needs a browser and a way to start the app from a shell. On the host both exist. The Open WebUI container was not checked. The browser leaves its screenshots in the working directory.
- The shell can change files. Read-only holds for the editing tools; for the shell it rests on the prompt.
- A session keeps the agents and instructions it started with. The change takes effect in the next session started through a wrapper.
- `gpt-6.2-sol` requires Copilot Pro+ (see "Vendor credentials in the wrappers" in the host notes). Without it the agent cannot run.
- The free `opencode/deepseek-v4.1-flash-free` has a usage limit, which the test runs reached.
