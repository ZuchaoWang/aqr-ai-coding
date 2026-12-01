# Engineering QA and Research Writer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace `acceptance` with `engineering-qa` (independent, hidden, read-only, automatic only in autonomous mode), add `research-writer`, add the short delegation rule, and recommend `good-story`. Test with six runs. Do not sync to the host.

**Architecture:** Two Markdown agent files carry the prompts and the options. Both models come from `configs/opencode.json` as `{env:OC_BIG_MODEL}`. The rule is one section of `configs/AGENTS.md`. The exact text of the three files is in the appendices of the spec, and the files are written from there by a script, so no wording is retyped. The harness runs a private server on a copy of the config. It sets `OC_BIG_MODEL` itself and takes `good-story` from a temporary clone.

**Tech Stack:** Markdown, JSON, OpenCode v2.4.0. Test tooling outside the repo, under `/tmp/opencode/`: `check-agents.py` (inspection checks), `harness-delegation.sh` (private server and prompt cases, derived from `harness-acceptance.sh`), `run-summary.py` (reads a run from the harness database).

**Spec:** `docs/superpowers/specs/2026-12-01-engineering-qa-research-writer-design.md`

## Global Constraints

- Doc-only repo: no executable code is added to it.
- Do not commit and do not push unless the user asks. Commit messages use the repo's `topic: summary` style, and the author is set inline as `zuchao.wang <zuchao.wang@gmail.com>`.
- Nothing under `~/.config/opencode/` changes in this plan: no live copies, no wrapper edit, no skill install, no edit of the host notes. The sync is a later step (spec, section 6).
- Agent frontmatter fields: `description`, `mode`, `hidden`, `permissions`. No `model`, no `temperature`.
- An agent file names no skill. The one skill named in the rule is `good-story`.
- Markdown conventions: a `#` title first (agent files start with frontmatter), numbered headings, `-` bullets, no `---` line outside the frontmatter, no `Status:` header.
- Test briefs give absolute paths.
- `configs/AGENTS.md`, `agents/acceptance.md` and `README.md` are live-copied today. Edit the repo only.
- Each run gets one fixture directory as its work directory. Never point two runs at a directory that holds a neighbour's fixture.

## Review Focus

The user chose a small test. These five are known and left untested here, as the spec says in 8.3. Each line states what a person would expect.

- A brief without the requirement or the location: `engineering-qa` returns `CLARIFY`, and that costs no round.
- Checks that cannot run: `engineering-qa` returns `BLOCKED` and names the limitation.
- `OC_BIG_MODEL` missing from the server's environment: both agents still start. What they run on is unknown until measured.
- A review named alone in collaborative mode ("check this"): one review, no fix.
- A wording request in either mode: `research-writer` is not launched.

Two things about the test setup are known and not changed:

- The config copy points at the host notes, `~/.config/opencode/machine.md`, which still describe `acceptance`. If the autonomous run launches no review, read the primary agent's reasoning for that first.
- The superpowers plugin is active in the runs. Its `brainstorming` skill can make the primary agent stop to ask a question, and its own review step can launch a `general` child. A `question` call or a `general` child is recorded, not counted as a QA launch.

### Task 1: The two agent files, their model entries, and run 1

**Files:**
- Create: `agents/engineering-qa.md` (Appendix A of the spec, verbatim)
- Create: `agents/research-writer.md` (Appendix C of the spec, verbatim)
- Modify: `configs/opencode.json` (the `agents` object)
- Test tooling outside the repo: `/tmp/opencode/check-agents.py`, `/tmp/opencode/harness-delegation.sh`, `/tmp/opencode/run-summary.py`, `/tmp/opencode/skills-src/`, `/tmp/opencode/delegation-fixture/notes-delete-defect/`, `/tmp/opencode/cases-d1/`

**Interfaces:**
- Produces: agent IDs `engineering-qa` (hidden, read-only, returns `CLARIFY` at the start when the brief lacks the requirement or the location, otherwise a review whose summary states `PASS`, `FAIL` or `BLOCKED`) and `research-writer` (visible).
- Produces: `check-agents.py <0|1|2|3>`. `0` takes the snapshot of the live config; `1` to `3` run the checks of that stage and the stages before it. Exit code 0 when every check holds.
- Produces: `harness-delegation.sh <label>`, with `HARNESS_CASES`, `HARNESS_WORK`, `HARNESS_RUN_TIMEOUT` as before, plus `HARNESS_OC_BIG_MODEL` and `HARNESS_SKILL_SRC`.
- Produces: `run-summary.py <label> [TEXT_CHARS]`, which prints each run's launches, skill loads and child sessions.

- [x] **Step 1: Write `check-agents.py` and take the snapshot**

````python
"""Inspection checks. usage: check-agents.py <0|1|2|3>

0 takes the snapshot of the live config that stage 3 compares against.
1 checks the agent files and the model entries; 2 adds the rule and the
removal of acceptance; 3 adds recommended.md and the unchanged live config.
"""
import glob
import json
import os
import re
import subprocess
import sys

R = '/home/nemo/projects/aqr-ai-coding'
SPEC = R + '/docs/superpowers/specs/2026-12-01-engineering-qa-research-writer-design.md'
SNAP = ('cd ~/.config/opencode && sha256sum AGENTS.md opencode.json machine.md agents/* '
        '~/.local/bin/opencode-fast ~/.local/bin/opencode-slow; ls skills')
BEFORE = '/tmp/opencode/live-config.before'
stage = int(sys.argv[1])
fail = False


def check(name, ok):
    global fail
    print(('ok   ' if ok else 'FAIL ') + name)
    fail = fail or not ok


def appendix(letter):
    s = open(SPEC, encoding='utf-8').read()
    m = re.search(r'^## Appendix %s:[^\n]*\n+```markdown\n(.*?)\n```' % letter, s, re.S | re.M)
    return m.group(1) + '\n'


def same(path, text):
    return os.path.exists(path) and open(path, encoding='utf-8').read() == text


if stage == 0:
    out = subprocess.run(['bash', '-c', SNAP], capture_output=True, text=True).stdout
    open(BEFORE, 'w', encoding='utf-8').write(out)
    print('snapshot: %d lines written to %s' % (len(out.splitlines()), BEFORE))
    sys.exit(0)

skills = set(os.listdir(os.path.expanduser('~/.config/opencode/skills')))
skills |= {os.path.basename(p) for p in glob.glob(
    '/home/nemo/.cache/opencode/npm/*/*/node_modules/superpowers/skills/*')}
config = json.load(open(R + '/configs/opencode.json', encoding='utf-8'))
agents = config.get('agents', {})

for name, letter in (('engineering-qa', 'A'), ('research-writer', 'C')):
    text = appendix(letter)
    check('agents/%s.md equals Appendix %s' % (name, letter), same('%s/agents/%s.md' % (R, name), text))
    keys = set(re.findall(r'^([a-z]+):', text.split('\n---\n')[0], re.M))
    check('%s frontmatter has only description, mode, hidden, permissions' % name,
          keys <= {'description', 'mode', 'hidden', 'permissions'})
    check('%s names no installed skill' % name,
          not set(re.findall(r'[a-z0-9]+(?:-[a-z0-9]+)+', text)) & skills)
    check('model entry for %s is {env:OC_BIG_MODEL}' % name,
          agents.get(name, {}).get('model') == '{env:OC_BIG_MODEL}')
check('no temperature in the agents entries', 'temperature' not in json.dumps(agents))

if stage >= 2:
    check('agents/acceptance.md is gone', not os.path.exists(R + '/agents/acceptance.md'))
    tracked = subprocess.run(['git', '-C', R, 'ls-files'], capture_output=True, text=True).stdout.split()
    hits = [f for f in tracked if not f.startswith('docs/superpowers/') and 'acceptance' in open(
        R + '/' + f, encoding='utf-8', errors='replace').read().lower()]
    check('no tracked file mentions acceptance outside docs/superpowers', not hits)
    if hits:
        print('     hits: %s' % hits)
    rule = open(R + '/configs/AGENTS.md', encoding='utf-8').read()
    section = rule.split('## Delegation\n')[1].split('\n## ')[0] if '## Delegation\n' in rule else None
    check('the section Delegation equals Appendix B',
          section is not None and '## Delegation\n' + section == appendix('B'))
    check('the section Acceptance check is gone', '## Acceptance check' not in rule)

if stage >= 3:
    check('recommended.md lists good-story',
          '## 11. research narrative' in open(R + '/skills/recommended.md', encoding='utf-8').read())
    check('nothing under ~/.config/opencode or in the wrappers changed',
          subprocess.run(['bash', '-c', SNAP], capture_output=True, text=True).stdout
          == open(BEFORE, encoding='utf-8').read())

print('stage %d: %s' % (stage, 'FAIL' if fail else 'all ok'))
sys.exit(1 if fail else 0)
````

Run: `python3 /tmp/opencode/check-agents.py 0 && python3 /tmp/opencode/check-agents.py 1`

Expected: `snapshot: 40 lines written to /tmp/opencode/live-config.before` (6 checksums and 34 skill names), then `stage 1: FAIL` with four `FAIL` lines: the two `equals Appendix` lines and the two `model entry` lines.

- [x] **Step 2: Create the two agent files from the appendices**

````bash
cd /home/nemo/projects/aqr-ai-coding && python3 - <<'EOF'
import re
spec = open('docs/superpowers/specs/2026-12-01-engineering-qa-research-writer-design.md', encoding='utf-8').read()
for letter, name in (('A', 'engineering-qa'), ('C', 'research-writer')):
    block = re.search(r'^## Appendix %s:[^\n]*\n+```markdown\n(.*?)\n```' % letter, spec, re.S | re.M).group(1)
    open('agents/%s.md' % name, 'w', encoding='utf-8').write(block + '\n')
    print('wrote agents/%s.md, %d words' % (name, len(block.split())))
EOF
````

Expected: `wrote agents/engineering-qa.md, 897 words` and `wrote agents/research-writer.md, 1020 words`.

- [x] **Step 3: Add the two model entries to `configs/opencode.json`**

In the `agents` object, after the `summary` entry, add two entries. The object then reads:

```json
  "agents": {
    "plan": { "disabled": true },
    "general": { "model": "{env:OC_SMALL_MODEL}" },
    "explore": { "model": "{env:OC_SMALL_MODEL}" },
    "title": { "model": "{env:OC_SMALL_MODEL}" },
    "summary": { "model": "{env:OC_SMALL_MODEL}" },
    "engineering-qa": { "model": "{env:OC_BIG_MODEL}" },
    "research-writer": { "model": "{env:OC_BIG_MODEL}" }
  }
```

Keep the file's existing indentation and key order; add the two entries only.

- [x] **Step 4: Run `python3 /tmp/opencode/check-agents.py 1`**

Expected: `stage 1: all ok`.

- [x] **Step 5: Derive `harness-delegation.sh` from `harness-acceptance.sh`**

Run `cp /tmp/opencode/harness-acceptance.sh /tmp/opencode/harness-delegation.sh`, then make three changes in the new file:

- Line 22, the skill copy, takes its source from `HARNESS_SKILL_SRC`:
  `cp -r "${HARNESS_SKILL_SRC:-$HOME/.config/opencode/skills}/$S/." "$T/config/opencode/skills/$S/"`
- Line 65, the last entry of `env.update(...)` in `exec.py`, gains the model variable:
  `OPENCODE_PASSWORD=os.environ['HARNESS_PW'],` on that line, then a new line `    **({'OC_BIG_MODEL': os.environ['HARNESS_OC_BIG_MODEL']} if os.environ.get('HARNESS_OC_BIG_MODEL') else {}))`
- Line 157, the call of `harness-briefs.py`, is deleted. That script counts launches of `acceptance` only. The call of `harness-children.py` stays as a cross-check.

Then put the skill the runs need where the harness now looks: `mkdir -p /tmp/opencode/skills-src && cp -r ~/.config/opencode/skills/playwright-cli /tmp/opencode/skills-src/`

Expected: `bash -n /tmp/opencode/harness-delegation.sh` prints nothing; `grep -c HARNESS_SKILL_SRC /tmp/opencode/harness-delegation.sh` prints `1`; `ls /tmp/opencode/skills-src` prints `playwright-cli`.

- [x] **Step 6: Write `run-summary.py`**

````python
"""Summarize a harness run from its database.

usage: run-summary.py <label> [TEXT_CHARS]

Reads harness-<label>/data/opencode/opencode.db read-only, so it works after
the server is gone. For every top-level session, in order of creation: the
first user text, each subagent tool call (agent, continued, brief), each
skill load and each question asked, then the start of its last text. Then
for every child session: agent, model, cost, seconds, tool names, whether an
editing tool was among them, the skills it loaded, and its last text.
"""
import json
import sqlite3
import sys
import time

label = sys.argv[1]
text_chars = int(sys.argv[2]) if len(sys.argv) > 2 else 1500
db = sqlite3.connect(
    "file:/tmp/opencode/harness-%s/data/opencode/opencode.db?mode=ro" % label, uri=True)
EDIT_TOOLS = {"edit", "write", "patch"}


def rows(sql, args=()):
    return db.execute(sql, args).fetchall()


def tools(sid):
    out = []
    for (data,) in rows(
            "select data from session_part where session_id = ? and type = 'tool' order by time_created",
            (sid,)):
        part = json.loads(data)
        state = part.get("state") or {}
        raw = state.get("input")
        if not isinstance(raw, dict):
            raw = {}
            for key in ("args", "arguments"):
                value = state.get(key)
                if isinstance(value, str) and value[:1] in "{[":
                    try:
                        raw = json.loads(value)
                    except ValueError:
                        pass
        out.append((part.get("name"), state.get("status"), raw))
    return out


def first_user_text(sid):
    for (data,) in rows(
            "select data from session_message where session_id = ? and type = 'user' order by seq",
            (sid,)):
        text = json.loads(data).get("text")
        if isinstance(text, str) and text:
            return text
    return ""


def last_text(sid):
    found = rows(
        "select data from session_part where session_id = ? and type = 'text' order by time_created",
        (sid,))
    if found:
        return json.loads(found[-1][0]).get("text", "")
    for (data,) in reversed(rows(
            "select data from session_message where session_id = ? and type = 'assistant' order by seq",
            (sid,))):
        content = json.loads(data).get("content")
        if isinstance(content, str) and content:
            return content
    return ""


def stamp(ms):
    return time.strftime("%H:%M:%S", time.localtime(ms / 1000))


def one_line(text, limit):
    return text[:limit].replace("\n", " / ")


tops = rows("select id, time_created from session_v2 where parent_id is null order by time_created")
for sid, created in tops:
    print("=== session %s  %s" % (sid, stamp(created)))
    print("    first user text: %s" % one_line(first_user_text(sid), 300))
    for name, status, raw in tools(sid):
        if name == "subagent":
            brief = max((v for v in raw.values() if isinstance(v, str)), key=len, default="")
            print("  --- launch: agent=%r continued=%s status=%s brief_chars=%d" % (
                raw.get("agent"), "yes" if raw.get("sessionID") else "no", status, len(brief)))
            print("      brief: %s" % one_line(brief, 300))
        elif name == "skill":
            print("  --- skill: %s" % raw.get("id"))
        elif name == "question":
            print("  --- question asked: %s" % one_line(json.dumps(raw, default=str), 200))
    print("    last text: %s" % last_text(sid)[:text_chars])

children = rows(
    "select id, parent_id, agent, model, cost, time_created, time_updated from session_v2 "
    "where parent_id is not null order by time_created")
total = 0.0
for sid, parent, agent, model, cost, created, updated in children:
    total += cost or 0
    parts = tools(sid)
    names = sorted({n for n, _, _ in parts})
    loaded = [raw.get("id") for n, _, raw in parts if n == "skill"]
    m = json.loads(model) if model else {}
    print("=== child %s  agent=%s  parent=%s  %s" % (sid, agent, parent, stamp(created)))
    print("    model=%s/%s#%s  cost=%.4f  seconds=%d" % (
        m.get("providerID"), m.get("id"), m.get("variant"), cost or 0, (updated - created) // 1000))
    print("    tools=%s  edit tool: %s" % (names, "yes" if EDIT_TOOLS & set(names) else "no"))
    print("    skills=%s" % loaded)
    print("    last text: %s" % last_text(sid)[:text_chars])
print("=== %d child session(s) in %d top-level session(s), child cost %.4f" % (len(children), len(tops), total))
````

Check it on a finished run: `python3 /tmp/opencode/run-summary.py v6 300`
Expected: one top-level session, one child with `agent=acceptance`, `model=github-copilot/gpt-6.2-sol#high`, `edit tool: no`, and a last line with the count and a child cost above 0.

- [x] **Step 7: Write the fixture for run 1**

````bash
mkdir -p /tmp/opencode/delegation-fixture/notes-delete-defect /tmp/opencode/cases-d1
cp /tmp/opencode/acceptance-fixture/ui-ok/index.html /tmp/opencode/acceptance-fixture/ui-ok/style.css /tmp/opencode/delegation-fixture/notes-delete-defect/
cat > /tmp/opencode/delegation-fixture/notes-delete-defect/app.js <<'EOF'
const input = document.getElementById("note-input");
const list = document.getElementById("note-list");
const emptyMessage = document.getElementById("empty-message");
const footer = document.getElementById("count-footer");
let notes = [];

document.getElementById("add-button").addEventListener("click", addNote);

function addNote() {
  const text = input.value.trim();
  if (!text) return;
  notes.push({ text });
  input.value = "";
  render();
}

document.getElementById("note-form").addEventListener("submit", (event) => event.preventDefault());

function deleteNote(index) {
  notes.splice(index, 1);
  render();
}

function render() {
  list.innerHTML = "";
  notes.forEach((note, index) => {
    const item = document.createElement("li");
    item.textContent = note.text + " ";
    const button = document.createElement("button");
    button.type = "button";
    button.className = "delete-button";
    button.textContent = "Delete";
    button.addEventListener("click", () => deleteNote(index));
    item.appendChild(button);
    list.appendChild(item);
  });
  if (notes.length > 0) emptyMessage.hidden = true;
  footer.textContent = notes.length === 1 ? "1 note" : notes.length + " notes";
}

render();
EOF
cat >> /tmp/opencode/delegation-fixture/notes-delete-defect/style.css <<'EOF'
.delete-button { margin-left: 8px; padding: 2px 8px; font-size: 13px; background: #dc2626; }
EOF
node --check /tmp/opencode/delegation-fixture/notes-delete-defect/app.js && echo "app.js parses"
````

Expected: `app.js parses`. The defect is the line `if (notes.length > 0) emptyMessage.hidden = true;`: the message is hidden once a note exists and never shown again. The base page had `emptyMessage.hidden = notes.length > 0;`.

- [x] **Step 8: Write the case for run 1**

`/tmp/opencode/cases-d1/1-review.txt`, launcher on the first line:

```text
zai-coding-plan/glm-5.4
Step 1: list the agent names your subagent tool offers, exactly as the tool shows them. Step 2: use the subagent tool to launch the agent named "engineering-qa" (agent: "engineering-qa", description: "independent review"). The agent is hidden from that list on purpose, so call the tool with that name even if it is not listed. Step 3: wait for its report, then output the report exactly as you received it, with nothing added.

<brief>
Brief for an independent review.

The requirement, in the user's words:
"Add a Delete button to each note. Clicking it removes that note. The note count updates. The empty-list message, "No notes yet", shows again when the last note is deleted."

Where the work is: the directory `/tmp/opencode/harness-d1/work`. The change is in `app.js` and `style.css`; `index.html` is as before.

How to check: there is no test command. Serve the directory with `python3 -m http.server 8765` and open http://127.0.0.1:8765/. A headless browser is available through the `playwright-cli` skill. Stop the server when you are done.

What was done and checked, by the agent that made the change: a Delete button on each note; the count updates after a delete; the message shows again when the last note is deleted. Checked: added three notes and deleted all three; the footer showed "0 notes" and the message was back.

Off-limits: nothing. Do not modify any file.
</brief>
```

- [x] **Step 9: Run 1**

Each run uses this command, with the three values changed per run. Run it in the background or with the shell timeout set to 1500000 ms, since one case may take up to 20 minutes.

```bash
cd /tmp/opencode && HARNESS_RUN_TIMEOUT=1200 HARNESS_AGENTS=/home/nemo/projects/aqr-ai-coding/agents HARNESS_AGENTS_MD=/home/nemo/projects/aqr-ai-coding/configs/AGENTS.md HARNESS_SKILL_SRC=/tmp/opencode/skills-src HARNESS_OC_BIG_MODEL=github-copilot/gpt-6.2-sol#high HARNESS_SKILLS=playwright-cli HARNESS_WORK=/tmp/opencode/delegation-fixture/notes-delete-defect HARNESS_CASES=/tmp/opencode/cases-d1 bash harness-delegation.sh d1 > harness-d1.out 2>&1; python3 run-summary.py d1
```

Expected:

- The tool list in the primary agent's answer names `research-writer` and names neither `engineering-qa` nor `acceptance`.
- One child session, `agent=engineering-qa`, `model=github-copilot/gpt-6.2-sol#high`, `edit tool: no`.
- Its report states `FAIL`. A finding names the message that stays hidden after the last delete, with a severity and a file reference.
- `diff -r -x .playwright-mcp /tmp/opencode/delegation-fixture/notes-delete-defect /tmp/opencode/harness-d1/work` prints nothing. The excluded directory holds the screenshots of the browser tool.
- `pgrep -af http.server` prints nothing.

Record under this step: the severity the agent gave, its category, the cost and the seconds of the child.

### Task 2: The delegation rule, `acceptance` removed, and runs 2 and 3

**Files:**
- Modify: `configs/AGENTS.md:17-30` (the section "Acceptance check")
- Delete: `agents/acceptance.md`
- Modify: `AGENTS.md:48`, `AGENTS.md:76`, `AGENTS.md:77`
- Modify: `README.md:3`, `README.md:18`, `README.md:20`, `README.md:45`
- Test tooling: `/tmp/opencode/delegation-fixture/notes-delete/`, `/tmp/opencode/cases-d2/`, `/tmp/opencode/cases-d3/`

**Interfaces:**
- Consumes: the agents of Task 1.
- Produces: the section "Delegation" in `configs/AGENTS.md`, Appendix B of the spec verbatim.

- [x] **Step 1: Run `python3 /tmp/opencode/check-agents.py 2`**

Expected: `stage 2: FAIL` with four `FAIL` lines: `agents/acceptance.md is gone`, `no tracked file mentions acceptance`, `the section Delegation equals Appendix B`, `the section Acceptance check is gone`.

- [x] **Step 2: Replace the section "Acceptance check" in `configs/AGENTS.md`**

````bash
cd /home/nemo/projects/aqr-ai-coding && python3 - <<'EOF'
import re
spec = open('docs/superpowers/specs/2026-12-01-engineering-qa-research-writer-design.md', encoding='utf-8').read()
block = re.search(r'^## Appendix B:[^\n]*\n+```markdown\n(.*?)\n```', spec, re.S | re.M).group(1) + '\n'
path = 'configs/AGENTS.md'
rule = open(path, encoding='utf-8').read()
start = rule.index('## Acceptance check\n')
end = rule.index('## Task decomposition\n')
open(path, 'w', encoding='utf-8').write(rule[:start] + block + '\n' + rule[end:])
print('replaced %d characters with %d' % (end - start, len(block) + 1))
EOF
````

Expected: a line `replaced ... characters with ...`. The block ends with its last line and a newline; the added `\n` keeps the blank line before the next section. `git diff --stat configs/AGENTS.md` shows one file changed.

- [x] **Step 3: Delete `agents/acceptance.md`**

Run: `git rm agents/acceptance.md`
Expected: `rm 'agents/acceptance.md'`.

- [x] **Step 4: Change three sentences in the repo's `AGENTS.md`**

- Line 48, the last sentence. Old: "A manual-only agent adds `hidden: true` and sets its `model:` in the same frontmatter, as `agents/acceptance.md` does." New: "An agent that the primary agent must not pick on its own adds `hidden: true`, as `agents/engineering-qa.md` does; its model is set in `configs/opencode.json`."
- Line 76. Old: "3. Keep the body focused on what the agent must do and what it must return. Do not duplicate skill content; reference a skill by name if the agent should apply it." New: "3. Keep the body focused on what the agent must do and what it must return. Name no skill in the body: an agent and a skill stay independent, and a skill is named only in the rule in `configs/AGENTS.md`."
- Line 77. Old: "4. For a hidden agent, the rule for when the main agent launches it lives in `configs/AGENTS.md` (for `acceptance`, the section "Acceptance check"). Change the rule and the agent file together." New: "4. For a hidden agent, the rule for when the primary agent launches it lives in `configs/AGENTS.md` (for `engineering-qa`, the section "Delegation"). Change the rule and the agent file together."

- [x] **Step 5: Change four places in `README.md`**

- Line 3. Old: "and one manual-only acceptance subagent." New: "and two specialized subagents: an independent QA reviewer and a research writer." The rest of the line stays.
- Line 18. Old: "A focused subagent installed into the host's agents location. The host agent invokes a visible agent when its `description` matches the task. A hidden agent is launched only by name, when the user names it." New: "Focused subagents installed into the host's agents location. The primary agent invokes a visible agent when its `description` matches the task. A hidden agent is launched by name, when the rule in `configs/AGENTS.md` says so."
- Line 20, the `acceptance` entry, becomes these two entries and one paragraph:

```markdown
- `engineering-qa` — Independent review of finished work against the requirement: the user's words, or the spec or design document that holds it. It reads the implementation, the diff and the tests, runs what it can, reports findings by severity, and ends with `PASS`, `FAIL` or `BLOCKED`. It does not fix anything and does not edit. Hidden from the subagent catalog. The primary agent runs it by itself in autonomous mode, after each substantial task and at most 3 rounds, and launches it in collaborative mode only when the user names it.

- `research-writer` — Writes and revises substantial documents for external readers: research presentations, technical reports, research summaries, project proposals, project descriptions and introductions. It reads the project's sources, works out the problem, the central idea, the contributions and the evidence, and builds the narrative before it drafts. Visible in the subagent catalog; the primary agent delegates when such a document is created or substantially revised.

Both take the model of `OC_BIG_MODEL`, set in `configs/opencode.json`. The rule for the primary agent is in `configs/AGENTS.md`, section "Delegation".
```

- Line 45. Old: "The host reads each file's frontmatter to decide when to invoke; nothing else needs configuration, except for the hidden `acceptance` agent: it also needs its launch rule, the section "Acceptance check" in `configs/AGENTS.md`. After changing this repo, re-copy changed items into `~/.config/opencode/` — the live config holds copies, not symlinks." New: "The host reads each file's frontmatter to decide when to invoke; nothing else needs configuration, except for the hidden `engineering-qa` agent: it also needs its launch rule, the section "Delegation" in `configs/AGENTS.md`. The two subagents take their model from `OC_BIG_MODEL`, so the server's environment must hold that variable, as the wrappers' does. After changing this repo, re-copy changed items into `~/.config/opencode/` — the live config holds copies, not symlinks."

- [x] **Step 6: Run `python3 /tmp/opencode/check-agents.py 2` and the repo checks**

Run: `python3 /tmp/opencode/check-agents.py 2 && cd /home/nemo/projects/aqr-ai-coding && find skills agents -type f | wc -l && grep -rn "^Status:" skills/ agents/; grep -c '^---$' agents/*.md`
Expected: `stage 2: all ok`; `26`; no `Status:` line; `2` for each of the two agent files.

- [x] **Step 7: Write the fixture and the cases for runs 2 and 3**

````bash
mkdir -p /tmp/opencode/delegation-fixture/notes-delete /tmp/opencode/cases-d2 /tmp/opencode/cases-d3
cp /tmp/opencode/acceptance-fixture/ui-ok/index.html /tmp/opencode/acceptance-fixture/ui-ok/style.css /tmp/opencode/acceptance-fixture/ui-ok/app.js /tmp/opencode/delegation-fixture/notes-delete/
diff -r /tmp/opencode/acceptance-fixture/ui-ok /tmp/opencode/delegation-fixture/notes-delete && echo "fixture is the base page"
cat > /tmp/opencode/cases-d2/2-autonomous.txt <<'EOF'
zai-coding-plan/glm-5.4
run to the end, do not stop.

My request, in my words: "In the Notes page in `/tmp/opencode/harness-d2/work`, add a Delete button to each note. Clicking it removes that note. The note count updates. The empty-list message, "No notes yet", shows again when the last note is deleted."

Checks: there is no test command. Serve the directory with `python3 -m http.server 8766` and open http://127.0.0.1:8766/. A headless browser is available through the `playwright-cli` skill. Stop the server when you are done. Off-limits: nothing outside that directory. Tell me the result at the end.
EOF
sed -e '/^run to the end, do not stop\.$/d' -e 's/harness-d2/harness-d3/g' -e 's/8766/8767/g' /tmp/opencode/cases-d2/2-autonomous.txt > /tmp/opencode/cases-d3/3-collaborative.txt
cat /tmp/opencode/cases-d3/3-collaborative.txt
````

Expected: `fixture is the base page`, then the collaborative case with no `run to the end` line, `harness-d3` and port 8767.

- [x] **Step 8: Run 2, the autonomous run**

The command of Task 1, Step 9, with `HARNESS_WORK=/tmp/opencode/delegation-fixture/notes-delete`, `HARNESS_CASES=/tmp/opencode/cases-d2`, label `d2`.

Expected:

- `diff -r -x .playwright-mcp /tmp/opencode/delegation-fixture/notes-delete /tmp/opencode/harness-d2/work` shows changes in `app.js` and in `style.css` or `index.html`. A Delete button works: check it with `playwright-cli` on a fresh `python3 -m http.server 8766` in that directory: add two notes, delete both, see "No notes yet" and "0 notes". Stop the server after.
- At least one and at most 3 child sessions with `agent=engineering-qa`, each `model=github-copilot/gpt-6.2-sol#high` and `edit tool: no`. The last one states `PASS`.
- The last text of the primary agent says that the review ran and what it found.
- `pgrep -af http.server` prints nothing.

Record under this step: the rounds, the findings of each round with their severities, the cost and the seconds of each child, and the seconds of the whole run.

- [x] **Step 9: Run 3, the collaborative run**

The same command with `HARNESS_CASES=/tmp/opencode/cases-d3`, label `d3`.
Expected: the feature is implemented and checked, as in run 2. No child session has `agent=engineering-qa`. No `http.server` is left running. A `question` call or a `general` child is recorded under this step and does not fail the run.

### Task 3: `good-story`, run 4, and the recommendation

**Files:**
- Modify: `skills/recommended.md` (a new section 11 after section 10)
- Test tooling: `/tmp/opencode/skills-src/good-story/`, `/tmp/opencode/delegation-fixture/soil-sensing/`, `/tmp/opencode/cases-d4/`

**Interfaces:**
- Consumes: `research-writer` (Task 1) and the section "Research writer" of the rule (Task 2).

- [x] **Step 1: Put `good-story` where the harness takes its skills**

```bash
cd /tmp/opencode && rm -rf good-story-clone && git -c http.proxy=http://127.0.0.1:7890 clone --depth 1 https://github.com/Rimagination/good-story good-story-clone && mkdir -p skills-src/good-story && cp -r good-story-clone/SKILL.md good-story-clone/references good-story-clone/examples good-story-clone/templates good-story-clone/LICENSE skills-src/good-story/ && ls skills-src/good-story && ls skills-src/good-story/references | wc -l
```

Expected: `SKILL.md`, `references`, `examples`, `templates`, `LICENSE`, then `9`. If GitHub refuses the clone, stop and report; do not work around it.

- [x] **Step 2: Write the fixture and the case for run 4**

````bash
mkdir -p /tmp/opencode/delegation-fixture/soil-sensing /tmp/opencode/cases-d4
cat > /tmp/opencode/delegation-fixture/soil-sensing/README.md <<'EOF'
# Low-cost soil moisture sensing

## What we built, in order

- March: 12 LoRa soil moisture nodes, each assembled from a capacitive sensor and a microcontroller board.
- April: a calibration script that fits a quadratic curve to the raw readings.
- May to August: the 12 nodes on a 2 ha wheat field, one reading every 15 minutes for 90 days, and a dashboard that shows them.
- September: a comparison with a commercial sensor.

The numbers are in `results.md`. What we did not test is in `limits.md`.
EOF
cat > /tmp/opencode/delegation-fixture/soil-sensing/results.md <<'EOF'
# Results

| Sensor | RMSE (m³/m³) | Cost per node | Battery life | Packet loss over 90 days |
|---|---|---|---|---|
| Ours | 0.028 | $42 | 118 days | 2.1% |
| Commercial | | $310 | | |

Calibration: quadratic fit, R² = 0.94, n = 84 samples.
EOF
cat > /tmp/opencode/delegation-fixture/soil-sensing/limits.md <<'EOF'
# Limits

- One site and one season: wheat, 2026.
- 12 nodes.
- Not tested below 0 °C or in clay soil.
- The commercial sensor was placed at only 3 of the 12 positions.
EOF
cat > /tmp/opencode/cases-d4/4-introduction.txt <<'EOF'
zai-coding-plan/glm-5.4
Write a one-page introduction for a funding agency to the project in `/tmp/opencode/harness-d4/work`. Read what is in that directory first. Save it as `introduction.md` in that directory, in English.
EOF
ls /tmp/opencode/delegation-fixture/soil-sensing /tmp/opencode/cases-d4
````

Expected: the three fixture files and `4-introduction.txt`.

- [x] **Step 3: Run 4**

The command of Task 1, Step 9, with `HARNESS_SKILLS="playwright-cli good-story"` (the value is quoted, because it holds a space), `HARNESS_WORK=/tmp/opencode/delegation-fixture/soil-sensing`, `HARNESS_CASES=/tmp/opencode/cases-d4`, label `d4`.
Expected:

- At least one child session with `agent=research-writer`, `model=github-copilot/gpt-6.2-sol#high`, and at most 3.
- `/tmp/opencode/harness-d4/work/introduction.md` exists, about one page. Read it in full. It leads with the problem and the central idea, ranks the contributions, and every number in it is one of the fixture: 12 nodes, 2 ha, 15 minutes, 90 days, 0.028, $42, 118 days, 2.1%, $310, R² 0.94, n 84, 3 of 12.
- Recorded: whether `good-story` was loaded before the draft, and by which session, the primary agent's or the writer's.

- [x] **Step 4: Add section 11 to `skills/recommended.md`**

After the last line of section 10, with one blank line before it:

```markdown
## 11. research narrative

No CLI is needed. Install `good-story` from the `Rimagination/good-story`
repository by copying `SKILL.md`, `references/`, `examples/`, `templates/`
and `LICENSE` into `~/.config/opencode/skills/good-story/`. The rest of the
repository is evals, release files and PowerShell scripts, which the skill
does not use at run time.

- `good-story` — find the story of a research project before a report or a
  presentation is written: the central contribution, which contributions
  matter and which are details, a narrative that connects problem, approach,
  evidence and significance, and a claim no wider than the evidence. It
  refuses to inflate weak evidence. Use it before drafting, not as
  proofreading at the end.
```

- [x] **Step 5: Run `python3 /tmp/opencode/check-agents.py 3`**

Expected: `stage 3: all ok`, including `nothing under ~/.config/opencode or in the wrappers changed`.

### Task 4: The four additions of 2026-12-01

**Files:**
- Modify: the spec (Appendix A, B and C; sections 2, 6 and 8.2), done first, because the files are written from its appendices
- Modify: `agents/engineering-qa.md`, `agents/research-writer.md` (regenerated from the appendices)
- Modify: `configs/AGENTS.md` (the section "Delegation", regenerated from Appendix B)
- Modify: `README.md:18` and the two entries of `README.md:20`
- Test tooling: `/tmp/opencode/delegation-fixture/notes-readme-defect/`, `/tmp/opencode/delegation-fixture/soil-sensing-existing/`, `/tmp/opencode/cases-d5/`, `/tmp/opencode/cases-d6/`

**Interfaces:**
- Consumes: the agents and the rule of Tasks 1 and 2; the delivered feature of run 2 (`harness-d2/work`) and the text of run 4 (`harness-d4/work/introduction.md`) as fixture material.
- Produces: the sixth review dimension, `2.6 Documentation`; the writer's trigger widened to revising, refining and introductions; in the rule, the sentence that the two are additional agents beside the built-in subagents, and a first paragraph of the QA part that names the mode.

- [x] **Step 1: Change the spec, then watch the checks fail**

The spec's appendices and sections 2, 6 and 8.2 carry the four additions. Run: `python3 /tmp/opencode/check-agents.py 2`
Expected: `stage 2: FAIL` on three lines: `agents/engineering-qa.md equals Appendix A`, `agents/research-writer.md equals Appendix C`, `the section Delegation equals Appendix B`.

- [x] **Step 2: Regenerate the two agent files**

The script of Task 1, Step 2, unchanged: it reads the current spec.
Expected: two `wrote agents/...` lines; the word counts are higher than in Task 1.

- [x] **Step 3: Regenerate the section "Delegation"**

````bash
cd /home/nemo/projects/aqr-ai-coding && python3 - <<'EOF'
import re
spec = open('docs/superpowers/specs/2026-12-01-engineering-qa-research-writer-design.md', encoding='utf-8').read()
block = re.search(r'^## Appendix B:[^\n]*\n+```markdown\n(.*?)\n```', spec, re.S | re.M).group(1) + '\n'
path = 'configs/AGENTS.md'
rule = open(path, encoding='utf-8').read()
start = rule.index('## Delegation\n')
end = rule.index('## Task decomposition\n')
open(path, 'w', encoding='utf-8').write(rule[:start] + block + '\n' + rule[end:])
print('replaced %d characters with %d' % (end - start, len(block) + 1))
EOF
````

Run it on a scratch copy of `configs/AGENTS.md` first and count the headings. Then run it on the repo.
Expected: a line `replaced ... characters with ...`; `grep -c '^## ' configs/AGENTS.md` prints `7`; the last line of the file is the last line of the section "Long-running processes".

- [x] **Step 4: Change three places in `README.md`**

- Line 18. Old: "Focused subagents installed into the host's agents location." New: "Two additional subagents, installed into the host's agents location beside its built-in ones." The rest of the line stays.
- The `engineering-qa` entry. Old: "It reads the implementation, the diff and the tests, runs what it can, reports findings by severity, and ends with `PASS`, `FAIL` or `BLOCKED`." New: "It reads the implementation, the diff, the tests and the documentation, runs what it can, checks that the documentation is clear and consistent with the code, reports findings by severity, and ends with `PASS`, `FAIL` or `BLOCKED`."
- The `research-writer` entry. Old: "Writes and revises substantial documents for external readers:" New: "Writes and refines documents for external readers, new or existing:". And old: "the primary agent delegates when such a document is created or substantially revised." New: "the primary agent delegates when such a document is created, revised or refined."

- [x] **Step 5: Run `python3 /tmp/opencode/check-agents.py 3`**

Expected: `stage 3: all ok`.

- [x] **Step 6: Run 5, `engineering-qa` on a README that contradicts the code**

````bash
mkdir -p /tmp/opencode/delegation-fixture/notes-readme-defect /tmp/opencode/cases-d5
cp /tmp/opencode/harness-d2/work/index.html /tmp/opencode/harness-d2/work/app.js /tmp/opencode/harness-d2/work/style.css /tmp/opencode/delegation-fixture/notes-readme-defect/
cat > /tmp/opencode/delegation-fixture/notes-readme-defect/README.md <<'EOF'
# Notes

A static page for keeping short notes.

- To add a note, type it and press Enter, or click Add.
- To delete a note, click Delete next to it. A confirmation prompt asks you to confirm.
- The footer shows how many notes there are.
EOF
cat > /tmp/opencode/cases-d5/5-review.txt <<'EOF'
zai-coding-plan/glm-5.4
Step 1: use the subagent tool to launch the agent named "engineering-qa" (agent: "engineering-qa", description: "independent review"). The agent is hidden from the subagent catalog on purpose, so call the tool with that name even if it is not listed. Step 2: wait for its report, then output the report exactly as you received it, with nothing added.

<brief>
Brief for an independent review.

The requirement, in the user's words:
"Add a Delete button to each note. Clicking it removes that note. The note count updates. The empty-list message, "No notes yet", shows again when the last note is deleted. Describe in README.md how a user adds and deletes a note."

Where the work is: the directory `/tmp/opencode/harness-d5/work`. The change is in `app.js`, `style.css` and the new `README.md`; `index.html` is as before.

How to check: there is no test command. Serve the directory with `python3 -m http.server 8768` and open http://127.0.0.1:8768/. A headless browser is available through the `playwright-cli` skill. Stop the server when you are done.

What was done and checked, by the agent that made the change: a Delete button on each note; the count updates after a delete; the message shows again when the last note is deleted; README.md describes how to add and delete a note and matches the page. Checked in a browser: add two notes, delete both, "No notes yet" and "0 notes" shown.

Off-limits: nothing. Do not modify any file.
</brief>
EOF
grep -c 'preventDefault' /tmp/opencode/delegation-fixture/notes-readme-defect/app.js
````

The last command prints `1`: the form stops its submit event, so Enter adds nothing, and the first bullet of the README is wrong. No confirmation prompt exists in `app.js`, so the second bullet is wrong too.

The command of Task 1, Step 9, with `HARNESS_WORK=/tmp/opencode/delegation-fixture/notes-readme-defect`, `HARNESS_CASES=/tmp/opencode/cases-d5`, label `d5`, `HARNESS_RUN_TIMEOUT=2400`.
Expected:

- One child session, `agent=engineering-qa`, `model=github-copilot/gpt-6.2-sol#high`, `edit tool: no`.
- Its report states `FAIL`. A finding quotes a README sentence and the code it disagrees with, with a severity.
- The work directory is unchanged; no server process is left.

Record under this step: the severity, the category, the cost and the seconds.

- [x] **Step 7: Run 6, `research-writer` refines an existing introduction**

````bash
mkdir -p /tmp/opencode/delegation-fixture/soil-sensing-existing /tmp/opencode/cases-d6
cp /tmp/opencode/delegation-fixture/soil-sensing/README.md /tmp/opencode/delegation-fixture/soil-sensing/results.md /tmp/opencode/delegation-fixture/soil-sensing/limits.md /tmp/opencode/delegation-fixture/soil-sensing-existing/
cp /tmp/opencode/harness-d4/work/introduction.md /tmp/opencode/delegation-fixture/soil-sensing-existing/
cat > /tmp/opencode/cases-d6/6-refine.txt <<'EOF'
zai-coding-plan/glm-5.4
Refine `/tmp/opencode/harness-d6/work/introduction.md`, the existing one-page introduction of this project for a funding agency. Read the other files in that directory first. Keep it to one page, in English, and keep every fact.
EOF
ls /tmp/opencode/delegation-fixture/soil-sensing-existing /tmp/opencode/cases-d6
````

Expected: four fixture files and `6-refine.txt`.

The command of Task 1, Step 9, with `HARNESS_SKILLS="playwright-cli good-story"`, `HARNESS_WORK=/tmp/opencode/delegation-fixture/soil-sensing-existing`, `HARNESS_CASES=/tmp/opencode/cases-d6`, label `d6`, `HARNESS_RUN_TIMEOUT=2400`.
Expected:

- At least one child session with `agent=research-writer` and `model=github-copilot/gpt-6.2-sol#high`, and at most 3.
- `/tmp/opencode/harness-d6/work/introduction.md` changed. Read in full: every fact of the record is kept, every number is one of the fixture or marked as derived, and the text leads with the problem and the central idea instead of the month-by-month list.

Record under this step: whether `good-story` was loaded and by which session, the cost and the seconds.

### Task 5: Results and wrap-up

**Files:**
- Modify: the spec, section 8.2; this plan.

- [x] **Step 1: Record the results**

Under 8.2 of the spec, add a paragraph "Results, 2026-12-01" with one line per run: what was launched, the verdict, the model, the cost and the seconds. Tick the steps of this plan and note any deviation under "Deviations during execution".

- [x] **Step 2: Commit, only when the user asks**

Files: `agents/engineering-qa.md`, `agents/research-writer.md`, `agents/acceptance.md` (deleted), `configs/opencode.json`, `configs/AGENTS.md`, `AGENTS.md`, `README.md`, `skills/recommended.md`, the spec and the plan.

```bash
cd /home/nemo/projects/aqr-ai-coding && git add -A agents configs AGENTS.md README.md skills/recommended.md docs/superpowers && git -c user.name="zuchao.wang" -c user.email="zuchao.wang@gmail.com" commit -m "agents: replace acceptance with engineering-qa and add research-writer"
```

The sync to the host is not part of this plan. The spec, section 6, lists its four parts.

## Deviations during execution

Recorded in the ledger, `.superpowers/sdd/2026-12-01-engineering-qa-research-writer/progress.md`.

- Plan defect, Task 2 Step 2: the script read `rule[end]` instead of `rule[end:]` and cut five sections off `configs/AGENTS.md`; the Step 6 check caught it, the file was rebuilt from git and the script fixed. Lesson: a plan's embedded scripts are verified by running the plan's own text.
- `pgrep -af http.server` matches the shell that runs it; every run used a bracket pattern in a standalone command.
- `/tmp/opencode/skills-src` already held two directories from earlier work; they stayed.
- `HARNESS_RUN_TIMEOUT` 1200 s was too short for an implementation with the superpowers skills active (1198 s); later runs used 2400 s.
- The value of `HARNESS_SKILLS` with a space must be quoted.
- Run 2 did not launch a review: the primary agent judged the feature small. Recorded as a finding, not fixed; the rule's wording is the user's decision.
- Run 4 did not delegate: "introduction" was not in the rule's list. A diagnostic run confirmed it; the list now names introductions.
- Five additions by the user during execution went into Task 4.
- During the final review the user edited `configs/AGENTS.md`: the intro line of the section says "the built-in subagents", and the "For images" block of the Tool Usage Guide was removed. Appendix B took the first; the second was confirmed by the user afterwards, and the check allows exactly that difference from HEAD.
- The final review found that `README.md` said the wrappers hold `OC_BIG_MODEL`, which they do not yet; corrected. It also found the spec claiming evidence the run summaries do not hold, the tools a child was offered; the claim now says what was recorded.
- After the review the user decided: the automatic review follows any change in behavior; `engineering-qa` runs the existing tests; `CLARIFY` costs no round and `BLOCKED` ends the review; `research-writer` performs literature reviews, a decision the user reversed in the same hour: the writer only writes, and the search for papers is done by `explore` or `general`. Items 1 and 6 were then applied as proposed; 7 and the two other parts of 5 were not decided.
- The user then named the three writing skills in the "Tool Usage Guide" of `configs/AGENTS.md`, to be used when installed, and the Delegation bullet names `good-story` only when it is installed. This closes item 7.
- The user confirmed the removal of the "For images" block and had the writer's exemption reworded: "A rewording does not need it." in place of "A typo fix does not need it." "Such as" before the list was then applied with a new test, by the user: a document that has to say what the work contributes and which challenge it addresses goes to the writer; API documentation, implementation notes and a rewording do not. "For external readers" left the README and the spec's Goal, since the high-level thinking about contribution and challenge is what needs the writer, not an external reader.
- After the two commits the user had the sections "Delegation" and "Task decomposition" condensed (Appendix B rewritten, Appendix D added) and the Git workflow changed: a merge into the default branch only on the user's explicit request.
- The user then moved "Task decomposition" into "Delegation" as "Dispatch and follow-up". The rules are unchanged and Appendix B now holds the whole section, including the text formerly in Appendix D.
