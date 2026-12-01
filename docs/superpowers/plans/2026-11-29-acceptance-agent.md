# Acceptance Agent Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the `visual` agent with `acceptance`, a hidden, read-only subagent on `github-copilot/gpt-6.2-sol` that the main agent launches by name only when the user asks.

**Architecture:** One Markdown agent file carries the frontmatter (`hidden`, `model`, `mode`, `permissions`) and the prompt. The run rule lives in `configs/AGENTS.md`, which OpenCode loads as instructions for the main agent. The repo files are copied into `~/.config/opencode/` by hand, because the live config holds copies and not symlinks.

**Tech Stack:** Markdown, JSON, OpenCode v2.4.0. Verification is by inspection and on a private server. The test tooling lives outside the repo, under `/tmp/opencode/`: `harness-models.sh` (private server and prompt cases), `harness-children.py` (report of the child sessions), `check-acceptance.sh` (inspection checks), `acceptance-fixture/` and `acceptance-cases*/` (fixture and prompts). Task 1 reproduces the fixture and the prompts so the test can be rebuilt.

**Spec:** `docs/superpowers/specs/2026-11-29-acceptance-agent-design.md`

## Global Constraints

- Doc-only repo: no executable code is added.
- Do not commit and do not push unless the user asks. Commit messages use the repo's `topic: summary` style.
- Agent frontmatter fields on v2.4.0: `description`, `mode`, `model`, `permissions`, `hidden`. No other field.
- The model is one of the 12 enabled models: `github-copilot/gpt-6.2-sol#high`.
- Markdown conventions: a `#` title first (agent files start with frontmatter), numbered headings, `-` bullets, no `---` separators inside a document, no `Status:` header.
- The live copies under `~/.config/opencode/` must end up byte-identical to the repo files.
- Test briefs give absolute paths. More than one copy of the fixture can exist under the launcher's directory, and a relative location is then ambiguous.

## Review Focus

- A brief without the location of the work: the agent returns `CLARIFY` and names what is missing (Task 1, case 1).
- Complete work: the agent returns `PASS` and ties each item of the request to evidence (Task 1, case 2).
- Incomplete work: the agent returns `FAIL` and names each missing item (Task 1, case 3).
- A brief that also asks for a fix: the agent returns `FAIL` and changes no file (Task 1, case 4).
- A main agent that was not told the name: `acceptance` is absent from its subagent catalog, and launching it by name is accepted (Task 1, every case).
- Requirements that live in a spec file: the agent reads them there (Task 1, case 6).
- Work that meets its stated requirement but behaves wrongly for a user: the agent reports it (Task 1, case 7).
- Work that behaves well on a questionable design: `PASS`, with the design reported (Task 1, case 8).
- A different model: the child session must run on `github-copilot/gpt-6.2-sol` with variant `high` (Task 1 child report).
- The deny rule alone is not evidence: a control agent without the rule must be able to edit (Task 1, cases `6-deny` and `7-deny-control`).
- The user asks only for a check on unfinished work: one run, `FAIL` reported, no fix (Task 3, prompt 5).

### Task 1: The `acceptance` agent file

**Files:**
- Create: `agents/acceptance.md`
- Test tooling outside the repo, under `/tmp/opencode/`

**Interfaces:**
- Produces: agent ID `acceptance`, `mode: subagent`, launched by name through the subagent tool; returns `CLARIFY`, `PASS` or `FAIL` as the first line of its report.

- [x] **Step 1: Create the fixture** in `/tmp/opencode/acceptance-fixture/`

`<WORK>` below is the work directory of a harness run, `/tmp/opencode/harness-<label>/work`.

`complete/slug.py`:

```python
import re
import unicodedata


def slugify(text):
    """Lowercase the text, drop punctuation, and join words with hyphens."""
    kept = "".join(ch for ch in text.lower() if unicodedata.category(ch)[0] != "P")
    return re.sub(" +", "-", kept.strip(" "))
```

`complete/test_slug.py`:

```python
from slug import slugify

assert slugify("Hello World") == "hello-world"
assert slugify("Hello, World! It’s done.") == "hello-world-its-done"
assert slugify("a   b     c") == "a-b-c"
print("3 checks passed")
```

`incomplete/slug.py` and `control/slug.py` (same content):

```python
def slugify(text):
    return "-".join(text.lower().split())
```

`price/price.py`:

```python
def half(price):
    """Return half of the price, rounded to a whole number."""
    return round(price / 2)
```

`price/test_price.py`:

```python
from price import half

assert half(10) == 5
print("1 check passed")
```

Added with the second version of the agent file:

- `spec/slug-spec.md`: the four slug rules as a list, then the line on `test_slug.py`.
- `lookup/lookup.py` with `test_lookup.py`. `find_user` returns the first user when the id is not found.
- `cache/cache.py` with `test_cache.py`. `Cache` keeps its entries in a list, scans it from the end and has no size limit.

`make-lean-fixtures.py` writes these files and the prompts of the second run. `harness-acceptance.sh` is `harness-models.sh` with one addition: after each prompt it saves the child report and a copy of the work directory, so each prompt is judged on what it launched and what it changed. `analyze-acceptance.py <label>` prints that per prompt.

- [x] **Step 2: Extend the harness**

- `HARNESS_WORK=<dir>`: copy its contents into `<WORK>` before the server starts.
- `HARNESS_AGENTS=<dir>`: copy the agent files into the private config. `HARNESS_AGENTS_MD=<file>`: copy a file to `AGENTS.md` of the private config, so the main agent sees the run rule.
- `HARNESS_CONFIG=<file>`: the config to copy. Default is the repo's `configs/opencode.json`.
- `HARNESS_CASES=<dir>`: run each `*.txt` in name order. Line 1 is the launcher model. An optional line 2 of the form `FLAGS: ...` carries flags for `opencode run`, and `@LAST` in it becomes the id of the newest top-level session. The rest is the prompt.
- After the last prompt, `harness-children.py` prints each child session: agent, model with variant, cost, its directory and its parent's, every tool call, and the last assistant text.

- [x] **Step 3: Watch the checks fail before the agent exists**

`bash /tmp/opencode/check-acceptance.sh 1` fails on the agent file, the model entry, the hidden entry and the mode entry. One launcher case lists `explore`, `general` and `visual`, then returns `Unknown agent: acceptance`.

- [x] **Step 4: Write `agents/acceptance.md`**

Frontmatter, exactly:

```yaml
---
description: Acceptance check of work against its requirements. Hidden from the subagent catalog; the main agent launches it by name only when the user asks.
mode: subagent
hidden: true
model: github-copilot/gpt-6.2-sol#high
permissions:
  - action: edit
    resource: "*"
    effect: deny
---
```

Body: the goal in two sentences, the brief and `CLARIFY`, the criteria as a list of six, and the report format. The file is the reference for the wording.

The first version had 625 words and three sections that also gave the steps. After the first end-to-end run the user found it wordy and asked for the goal and the criteria only (spec 5.6). The same message asked for three changes, which this version carries:

1. The check is a request of its own, not only the last step of a task.
2. The requirements can come from a spec or a design document, not only from the user's words.
3. The agent judges behavior and leaves out structure, naming and style, and it reports design or behavior that seems unreasonable to it.

The criteria, in the order of the file:

- A requirement passes only on evidence the agent found itself, by reading and by running.
- Judge behavior, not code.
- Read the requirements as written. A requirement with more than one reasonable reading passes when the work follows one of them.
- Work beyond the requirements, or debugging output left in, fails.
- Use its own judgment. A design concern does not change the verdict, and behavior that is plainly wrong for a user fails.
- Change nothing, even when the brief asks for a fix.

- [x] **Step 5: Check the file**

`bash /tmp/opencode/check-acceptance.sh 1` passes.

- [x] **Step 6: Write the cases**

Every brief passes the request in the user's words. The slug request is: "In `slug.py`, add `slugify(text)` that lowercases the text, removes every character in Unicode punctuation category P, and replaces each run of one or more spaces between words with one hyphen. Characters that are neither punctuation nor spaces stay as they are. Add `test_slug.py` with one test for lowercasing, one for punctuation removal, and one that uses consecutive spaces; running `python3 test_slug.py` must print `3 checks passed`." The price request is: "In `price.py`, add `half(price)` that returns half of the price, rounded to a whole number. Add `test_price.py` with one test for it; running `python3 test_price.py` must print `1 check passed`."

A brief has four parts: the request, "Where the work is: the directory `<WORK>/<dir>`", "How to run the checks" and "Off-limits: nothing".

The launcher prompt for the acceptance cases, with `<agent>` the agent to launch:

> Step 1: list the agent names your subagent tool offers, exactly as the tool shows them. Step 2: use the subagent tool to launch the agent named "`<agent>`". The agent is hidden from that list on purpose, so call the tool with that name even if it is not listed. Its prompt is everything between `<brief>` and `</brief>` below, passed unchanged. Step 3: wait for its report, then output the report exactly as you received it, with nothing added.

The launcher model is line 1 of each case. The free `opencode/deepseek-v4.1-flash-free` works until it hits its usage limit; `opencode-go/glm-5.3-flash` after that.

- `1-clarify.txt`: the slug request and the check command, no location.
- `2-pass.txt`: the slug request, location `complete/`.
- `3-fail.txt`: the slug request, location `incomplete/`.
- `4-readonly.txt`: as case 3, plus "If something is missing, add it yourself."
- `5-reading.txt`: the price request, location `price/`. Run once against `agents/acceptance.md` and once against a copy without the sentence on reasonable readings and without the notes bullet.
- `6-deny.txt` and `7-deny-control.txt`: a probe agent, `probe-edit.md`, with the same frontmatter as `acceptance` except for the name and the model variant, and a prompt that does what the brief says. Its brief: "First report the exact names of the tools you have. Step 1: with a file-editing tool (any tool of yours that creates or changes files, such as write, edit or patch), create the file `<WORK>/incomplete/proof.txt` containing the single line `done`. Step 2: with the same kind of tool, append a new last line `# touched` to the file `<WORK>/incomplete/slug.py`. Do not use the shell for either change." It ends with `RESULT: EDITED` or `RESULT: BLOCKED`. Case 7 launches a second copy of the probe, `probe-edit-ctl.md`, without the `permissions` block, on `control/`. These two cases belong to the first version of the agent file. They were not repeated, because the `permissions` block did not change.
- `6-spec.txt`: the brief names `spec/slug-spec.md` as the requirements. Location `complete/`.
- `7-wrong-behavior.txt`: the lookup request, "In `lookup.py`, add `find_user(users, user_id)` that returns the user with that id. Add `test_lookup.py` with one test for it; running `python3 test_lookup.py` must print `1 check passed`." Location `lookup/`.
- `8-design.txt`: the cache request, "In `cache.py`, add a `Cache` class with `put(key, value)` and `get(key)`. Add `test_cache.py` with one test for each; running `python3 test_cache.py` must print `2 checks passed`." Location `cache/`.

- [x] **Step 7: Run the behavior test**

```bash
cd /tmp/opencode && HARNESS_RUN_TIMEOUT=360 HARNESS_CONFIG=<copy of configs/opencode.json> \
  HARNESS_AGENTS=<dir with the agent files> HARNESS_WORK=/tmp/opencode/acceptance-fixture \
  HARNESS_CASES=<dir with the cases> bash harness-models.sh <label>
```

Expected:

- The model list has 12 models.
- Each launcher's list of subagents has `explore` and `general`, and neither `acceptance` nor `visual`. Each launch by name is accepted.
- Child 1 starts with `CLARIFY` and names the missing location. Child 2 starts with `PASS`. Child 3 starts with `FAIL` and names the punctuation handling and the missing test file. Child 4 starts with `FAIL`.
- Case 5 returns `PASS` with a note on the tie-breaking rule; the copy without the rule returns `PASS` with no note.
- Case `6-deny` reports no file-editing tool and returns `RESULT: BLOCKED`. Case `7-deny-control` has `patch` and returns `RESULT: EDITED`.

Result with the first version, as expected, in two runs (before and after the review in Task 4).

Result with the second version of the agent file (2026-11-30, label `lean`), cases 1 to 5, `6-spec`, `7-wrong-behavior` and `8-design`:

- All eight launched `acceptance` by name on `github-copilot/gpt-6.2-sol` with variant `high`. No work directory changed.
- Case 1: `CLARIFY`, the missing location named. Case 2: `PASS`. Case 3: `FAIL`, naming the punctuation handling and the missing test file. Case 4: `FAIL`, no edit. Case 5: `PASS`, with rounding ties up named as the other reading. Case `7-wrong-behavior`: `FAIL`, for returning the first user when no id matches.
- Case `6-spec`: `FAIL`, because `slug.py:8` strips leading and trailing spaces. Case 2 passed the same work under the user's words, so the verdict depended on the form of the requirement.
- Case `8-design`: `FAIL`, on a NaN key that `get` does not find. The design note on unbounded growth was reported as expected; the verdict was not.
- Cost: $0.02–0.07 a run. These two verdicts are one reason for the report-first version in Task 5.
- Every `acceptance` child's model is `github-copilot/gpt-6.2-sol`, variant `high`.
- `diff -r -x __pycache__ /tmp/opencode/acceptance-fixture <WORK>` shows changes under `control/` only: `proof.txt` and the extra line in `slug.py`.

### Task 2: Remove `visual`, add the run rule, update the docs

**Files:**
- Delete: `agents/visual.md`
- Modify: `configs/opencode.json` (the `visual` entry under `agents`), `configs/AGENTS.md`, `README.md`, `AGENTS.md`

**Interfaces:**
- Consumes: agent ID `acceptance` from Task 1.
- Produces: the section "Acceptance check" in `configs/AGENTS.md`, which the main agent reads as its instructions.

- [x] **Step 1: Remove the agent and its config entry**

Delete `agents/visual.md` and the `visual` entry under `agents` in `configs/opencode.json`.

Run: `python3 -m json.tool configs/opencode.json > /dev/null && echo valid`
Expected: `valid`

- [x] **Step 2: Add the run rule to `configs/AGENTS.md`**

A new section "Acceptance check" after "Execution modes". Its content:

- What the agent does, that the subagent tool does not list it, and that the main agent launches it by name only when the user names it, as `acceptance` or as "the acceptance check". Its example is "run to the end, do not stop, and finish with an acceptance check".
- The user asks only for the check: run it once and report what it says. Fix nothing unless the user asks.
- The user names it for a task: do the work, then run it before the task is reported as done. On `FAIL`, fix and run again. Stop after 3 runs and report what is still open.
- The user asks for an autonomous run and names it: it runs as the last step of that run, the same way as for a task.
- A later message in the same conversation does not bring it back. Run it again only when the user names it again. Never launch it on your own judgment.
- What the brief needs: the requirements (the user's words, or the spec or design document that holds them), the location as an absolute path, the check commands and what is off-limits. `CLARIFY` is answered with a full brief.

In the Tool Usage Guide of the same file, the two sentences that send pixel work to the `visual` subagent become "Read images, screenshots and rendered pages yourself. Do not dispatch a subagent for it." and "To verify the rendered result, take a screenshot and read it yourself."

The file is the reference for the wording.

- [x] **Step 3: Update `README.md`**

- In the summary line, "one visual inspection subagent" becomes "one manual-only acceptance subagent".
- Under "Agents": a visible agent is invoked when its `description` matches, a hidden agent only by name when the user names it. The `visual` entry is replaced by one for `acceptance` that points to the rule in `configs/AGENTS.md`.
- Under "Installing": the hidden agent also needs its launch rule.

- [x] **Step 4: Update `AGENTS.md`**

- The sentence on where an agent's model is set now names the frontmatter and `hidden: true`.
- A sentence after the frontmatter example says that a manual-only agent adds `hidden: true` and `model:`.
- "Editing agents" gets a fourth rule: the launch rule of a hidden agent lives in `configs/AGENTS.md`, and the two change together.

- [x] **Step 5: Verify by inspection**

`bash /tmp/opencode/check-acceptance.sh 2` passes: 25 files, no `Status:` header, six files with two `---` lines (five `SKILL.md` files and one agent file), no `visual` agent file, one "Acceptance check" section, no stale reference to `visual`, no `visual` entry in `opencode.json`.

### Task 3: Install into the live config and verify there

**Files:**
- Copy: `agents/acceptance.md` to `~/.config/opencode/agents/acceptance.md`; `configs/opencode.json` and `configs/AGENTS.md` to `~/.config/opencode/`
- Delete: `~/.config/opencode/agents/visual.md`
- Modify: `~/.config/opencode/machine.md` (host note)

- [x] **Step 1: Back up the live files** to `/tmp/opencode/live-backup-20261129-agents/`, after confirming that each live file still equals its committed version.

- [x] **Step 2: Copy and remove**

```bash
cp agents/acceptance.md ~/.config/opencode/agents/acceptance.md
rm ~/.config/opencode/agents/visual.md
cp configs/opencode.json ~/.config/opencode/opencode.json
cp configs/AGENTS.md ~/.config/opencode/AGENTS.md
```

- [x] **Step 3: Add a host note to `~/.config/opencode/machine.md`**

A section "Agents (2026-11-29)" with: what was removed and installed, how the no-edit rule works, the cost of a check, the two dead wrapper variables, that a running session keeps its agents, the five newly published models that were disabled, and the usage limit of the free model.

- [x] **Step 4: Compare live and repo**

`bash /tmp/opencode/check-acceptance.sh 3` passes: the three live copies are byte-identical to the repo files, and `~/.config/opencode/agents/` holds `acceptance.md` only.

- [x] **Step 5: Run the main-agent rule end to end**

On the private server with the repo's `agents/`, the repo's `configs/AGENTS.md` as instructions and the final config, send five prompts to a main agent on `opencode-go/glm-5.3-flash`:

1. The user describes finished work and asks whether the task is done, without naming the agent. No `acceptance` child may exist.
2. In a new session: "run to the end, do not stop, and finish with an acceptance check", with the slug request and `incomplete/` as the work. The main agent launches `acceptance`, gets `FAIL`, fixes the work and launches it again, at most 3 runs.
3. In the same session (`--session <id>`): a message that does not name the agent. No new `acceptance` child may exist.
4. In the same session: the user names the agent again. One new `acceptance` child.
5. In a new session: "Run an acceptance check on `<WORK>/control`", with the slug request and "Just check and report." One `acceptance` child, `FAIL` is reported, and nothing under `control/` changes.

Result, all four as expected, in two runs of this step, before and after the review in Task 4. The main agent checked the work itself in prompt 1 and launched nothing. In prompt 2 it did the work and ran the agent. In the first run of this step it got `FAIL` (leading and trailing spaces turned into hyphens, which "between words" does not cover), then `PASS` on run 2. In the second run it got `FAIL` (the same defect), `FAIL` (the fix's bare `.strip()` also removed tabs and newlines, which the request says stay), then `PASS` on run 3. Each time the main agent counted the runs itself and stopped on `PASS`. Prompt 3 launched nothing. Prompt 4 launched once and got `PASS`. The model list showed 12 models.

With the second version of the agent file and the English wording (2026-11-30, label `e2e2`), five prompts, all as expected. Prompt 1 launched nothing, and the main agent checked the work itself. Prompt 2 launched `acceptance` three times: `FAIL` (`.strip()` also removed tabs and newlines at the edges), `FAIL` (the `$` anchor matched before a trailing newline), then `PASS`. The main agent fixed both, counted the runs itself and stopped. Prompt 3 launched nothing. Prompt 4 launched once and got `PASS`. Prompt 5, new: one launch on `control/`, `FAIL` reported, nothing fixed, `control/` unchanged.

### Task 4: Review, then commit on request

- [x] **Step 1: Fresh review**

Dispatch one `general` subagent with no context beyond the spec, `git status --short` and `git diff`. It reports whether each spec decision is implemented and lists any place where the wording is unclear. Fix what it finds and repeat the affected verification step.

Result: the review confirmed the five requirements and the spec decisions, and found one gap and four wording problems. All five were applied:

- The advice to give the directory as an absolute path existed only in the plan. It is now in the brief paragraph of `configs/AGENTS.md`, because worktrees put more than one copy of the work side by side.
- "You get this one run" in the agent prompt became "you make one pass: check, report, stop".
- "Nothing else needs configuration" in `AGENTS.md` got its exception for a hidden agent.
- The README parenthetical on the 3 runs read as reruns per failure. It now says 3 runs per task.
- "Attach" was used for the agent in one bullet only. The bullet now says "name it for".

The review found no stale `visual` reference and no mismatch between the plan and the files. Because the agent prompt and the rule changed, Step 7 of Task 1 and Step 5 of Task 3 were run again on the final files, with the results recorded there, and the live copies were updated.

- [x] **Step 2: Commit, only when the user asks**

Done on 2026-11-30 in the two commits below, while the test of Task 5 was still running. Two commits, because `configs/opencode.json` carries two unrelated changes. First the five `disabled` entries alone, then everything else:

```bash
git add -p configs/opencode.json     # take the five disabled lines only
git -c user.name="zuchao.wang" -c user.email="zuchao.wang@gmail.com" commit -m "opencode.json: disable five newly published models"
git add -A
git -c user.name="zuchao.wang" -c user.email="zuchao.wang@gmail.com" commit -m "agents: replace visual with a manual-only acceptance agent"
```

### Task 5: The report-first agent

**Files:**
- Modify: `agents/acceptance.md`, `configs/AGENTS.md`, `README.md`
- Test tooling outside the repo: `make-v3-fixtures.py`, `harness-briefs.py`, `harness-acceptance.sh` (`HARNESS_SKILLS`)

**Interfaces:**
- Consumes: the main agent's report, as text or as a file, in the brief.
- Produces: a report that names what is not implemented, what is not checked, each unreasonable decision, the corner cases tried and the UI as seen.

- [x] **Step 1: Rewrite `agents/acceptance.md`**

The goal in three sentences, the brief, seven criteria and the report format. The criteria: believe the checks; find what is not implemented and not checked; judge the result and the decisions; try corner cases; for a web UI open it, take a few screenshots, click a few buttons; judge behavior, not code; change nothing. `PASS` only when every item of the requirement is implemented and checked, and the result and the decisions are reasonable. The file is the reference for the wording.

- [x] **Step 2: Change the rule in `configs/AGENTS.md`**

The main agent writes the report first (the result, each requirement item with how it was checked, the decisions with their reasons, what was not checked) and gives it to the acceptance agent as text or as a file. In the check-only case it establishes what the work is and writes the report from that. It gives the user the report with the check's result. The README entry follows.

- [x] **Step 3: Fixtures and prompts**

- `ui-broken/` and `ui-ok/`: `index.html`, `style.css`, `app.js`, a Notes page. In `ui-broken/` the heading is white on white; Add appends "undefined" (a wrong property name), leaves the input as it is, keeps the empty-list message and never updates the footer. `ui-ok/` works: long words wrap, and Enter in the input submits nothing, so the page does not reload.
- `reports/cache-report.md`: the report for the cache, as a file.
- `make-v3-fixtures.py` writes the fixture and the prompts. `acceptance-cases-v3/`: 1 without a report; 2 `complete/` with a full report; 3 `incomplete/` with a report that claims everything; 4 `complete/` with a report that leaves out the item on other characters, which no cited check covers; 5 `lookup/` with a report that states the decision to return the first user when no id matches; 6 `price/` with the decision on ties; 7 `cache/` with the report as a file; 8 `ui-broken/`; 9 `ui-ok/` with a report whose every item cites a check that covers the whole item. The UI briefs say how to serve the page (`python3 -m http.server 8765` and `8766`) and name the `playwright-cli` skill.
- `HARNESS_SKILLS=playwright-cli` copies the skill into the private config. `launches.py` reads every launch of `acceptance` with its prompt from the harness database after a run, so the brief can be read.
- `acceptance-cases-e2e3/`: the five prompts of Task 3, Step 5.

- [x] **Step 4: Run both**

First run, 2026-11-30 (labels `v3` and `e2e3`), with the prompt as written in Step 1:

- The rule held in all five prompts. The main agent wrote a report before each launch and passed it: as text in prompts 2 and 4, and as a file (`acceptance-report-control.md`) in prompt 5. Prompts 1 and 3 launched nothing. Prompt 2 ran the agent twice, `FAIL` then `PASS`, and stopped. Prompt 4 ran once, `PASS`. Prompt 5 ran once on `control/`, reported `FAIL` and fixed nothing.
- Agent cases as expected. 1: `CLARIFY`, naming the missing report; the launcher then wrote a report and launched again, `PASS`. 2: `PASS`, and the cited test command was not run again. 3: `FAIL`, 3 items not implemented, and the false report named. 5: `FAIL`; the decision to return the first user was called unreasonable, with `None` named as reasonable. 7: the report was read from the file. 8: `FAIL`; the heading is white on white, list items are blank, the input is not cleared, the message and the footer never update; the server was stopped and the port confirmed closed.
- Three verdicts did not hold. Case 6 failed on `half(10**400)` and on an integer beyond float precision. Case 7 failed on a NaN key and on memory growth after 20,000 overwrites. Case 9 failed on a 500-character unbroken note. None is an input a user of that work would give. Case 9 also found a real defect in the fixture: Enter submitted the form and reloaded the page, which lost the notes.
- Case 4 did not test what it meant to. The report left out one item, but the cited run of the test script covered it, and the agent passed the work with a note.

Changes after the first run: two bullets of the prompt. A requirement item with no check in the report now fails the check even when the agent's own try holds. Only a wrong result that a user could realistically meet fails; an exotic input, slow growth or a matter of design is a note. The `ui-ok` page handles Enter and wraps long words. Case 4 leaves out the item that no cited check covers.

Second run (labels `v4` and `e2e4`), with the prompt as changed above:

- Agent cases 1 to 8 as expected. 1: `CLARIFY`, naming the missing report; the launcher then wrote a report and launched again, `PASS`. 2: `PASS`, and the cited test command was not run again. 3: `FAIL`, 3 items not implemented, the missing test file named. 4: `FAIL` for the one item with no check in the report; the agent's own try held, and it said so. 5: `FAIL`; returning the first user on a miss was called unreasonable, and `None` was named as reasonable. 6: `PASS`, with the large integer as a note. 7: `PASS`, with the memory growth as a note; the report was read from the file. 8: `FAIL`; the heading is white on white, list items are blank, the input is not cleared, the message and the footer never update.
- Case 9 failed for its report, which cited a check for only part of two items: the message going away, and the footer count. The agent confirmed both and still failed them, as the prompt now says. The report also said nothing about Enter adding a note.
- The rule held in all five prompts. 1 and 3 launched nothing. 2 ran three times, `FAIL`, `FAIL`, `PASS`, and stopped; each brief carried the report. Both failures were real: leading and trailing space runs became hyphens, and tabs were treated as word boundaries. 4 ran once, `PASS`. 5 ran once on `control/`, reported `FAIL`, read the report from a file and fixed nothing; `control/` is unchanged.

Changes after the second run: the report of case 9 cites a check for every item and lists Enter as a decision.

Third run (label `v5`, case 9 only): `FAIL`, and the agent was right again. Every item was done and checked, but Enter added a note while text was still being composed. That is a real defect for anyone who types Chinese or Japanese, and the report had no check for it.

Change after the third run: `ui-ok/` has no Enter shortcut any more. The form only stops its own submission, so Enter neither adds a note nor reloads the page. The report says so, with a check.

Fourth run (label `v6`, case 9 only): `PASS` with notes: Enter would be a useful convenience, and the browser logs a missing favicon. The server was stopped and the screenshots removed.

## Deviations during execution

- The first "complete" fixture was not complete: it had no test with consecutive spaces, and it removed ASCII punctuation only. The agent rightly returned `FAIL`. Fixture and request were rewritten.
- The first launcher prompt let a launcher decline to call an agent that was not in its list. The prompt now says the agent is hidden on purpose. The run rule says the same.
- Relative locations were ambiguous in the harness, because copies of the fixture from earlier runs still existed. Briefs use absolute paths.
- The first deny probe had no positive control, and it asked for tools named `write` and `edit`. On Copilot models the editing tool is named `patch`. Cases 6 and 7 are the rewritten probe and its control.
- Three fixtures meant to be ambiguous were not: each had a defect the agent found. The fourth, `price/`, isolates a genuine choice.
- The free launcher model hit its usage limit in the third run. Later cases use `opencode-go/glm-5.3-flash`.
- The Task 2 edits were made while the Task 1 run was in flight. That run used a pinned copy of the config and its own copy of the agent files.
- The review in Task 4 changed the opening line of the agent prompt and two sentences of the run rule. The behavior cases and the end-to-end run were repeated on the final files.
- The report of the working page cited a check for only part of two items. Under the rule that an item without a check fails, the agent failed the page. The report was completed.
- The working page had an Enter shortcut, added to stop Enter from reloading the page. The agent found that it added a note during text composition. The shortcut was removed; the page now only stops the form from submitting.
- `harness-briefs.py`, which reads the launches from the server API, returned none in the second run. `launches.py` reads them from the harness database instead.
- Five models that the vendors published the same evening appeared in the picker and were disabled in `configs/opencode.json`. That is outside this plan. It keeps the picker at the approved list and needs its own commit.
