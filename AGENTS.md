# AGENTS.md

This file provides guidance to the coding agent when working with code in this repository.

## Repository purpose

This repository holds custom AI-coding skills and agents. Skills are reusable principles, criteria, and workflows read and applied by the host agent. Agents are focused subagents dispatched by the host for specific tasks. Each skill is a self-contained directory with a `SKILL.md`, optionally with a `reference/` tree of explanatory docs. Each agent is a single markdown file with YAML frontmatter. Skills and agents are designed to compose with execution methodology skills (e.g. Superpowers) but are not tied to any specific one.

All skills in this repo are **doc only**. No skill ships executable code. Their effect comes from being read and applied. Agents may ship a small amount of inline guidance but no executable code either.

## Layout

```
skills/
  <skill-name>/
    SKILL.md                  # skill definition: YAML frontmatter + body
    reference/                # explanatory docs loaded on demand; subfolders allowed
skills/recommended.md        # third-party skills worth installing (doc, not a skill)
agents/<agent-name>.md        # subagent definition: YAML frontmatter + body
configs/                      # opencode global config (AGENTS.md, opencode.json)
```

Each `SKILL.md` starts with YAML frontmatter:

```yaml
---
name: <skill-name>
description: <one-paragraph description used by the host agent to decide invocation>
disable-model-invocation: <true | false | omit>
---
```

`disable-model-invocation: true` marks a skill manual-only (the host agent will not auto-invoke it based on context; the user must name it explicitly). Omit the field or set it `false` for auto-invocable skills.

Each agent file uses the opencode v2 subagent frontmatter:

```yaml
---
description: <one-line description used by the host to decide dispatch>
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: <allow | deny>
---
```

`mode: subagent` runs the agent as an isolated subagent dispatched by the host. An `effect: deny` rule on the `edit` action takes away the agent's file-editing tools. Its shell is not restricted, so read-only also rests on its text. An agent that the primary agent must not pick on its own adds `hidden: true`, as `agents/engineering-qa.md` does; its model is set in `configs/opencode.json`.

## Skills and agents currently in this repo

See `README.md` — it is the single source for the skill and agent lists, their descriptions, and the auto-invocable vs manual-only split.

## Conventions inside skill and agent files

- Markdown files start with a top-level heading (`# Title`).
- Reference docs use numbered headings and `-` bullets. No `---` horizontal separators.
- `SKILL.md` files use YAML frontmatter — they are skill definitions, distinct from project docs.
- Agent files use the subagent frontmatter shown above.

## Editing skills

When editing a skill:

1. Read the existing `SKILL.md` first to understand the skill's scope and invocation policy.
2. Match the conventions of existing files in the same skill (numbered headings, `-` bullets, no `---`, no `Status:` header).
3. Cross-check the split: `aqr-code-pattern` covers code quality, project layout, frontend architecture, and stack styles; `aqr-design-system` covers design-system application; `aqr-doc-pattern` covers docs layout, doc content, and doc formatting; `aqr-project-principle` covers working standards only; `aqr-cleanup` is an on-demand action, not a standing criterion. None of the standing criteria should overlap.
4. If a reference change affects invocation behavior, update `SKILL.md` accordingly.

## Editing agents

When editing an agent:

1. Read the existing agent file first to understand its scope, `mode`, and `permission`.
2. Keep the `description` accurate — the host uses it to decide when to dispatch the agent.
3. Keep the body focused on what the agent must do and what it must return. Name no skill in the body: an agent and a skill stay independent, and a skill is named only in the rule in `configs/AGENTS.md`.
4. For a hidden agent, the rule for when the primary agent launches it lives in `configs/AGENTS.md` (for `engineering-qa`, the section "Delegation"). Change the rule and the agent file together.

## Installing skills and agents

These are opt-in. Skills that state a universal floor are typically installed at user scope; taste-based skills at project scope, only in projects that want them. Copy or symlink each item verbatim into the host's location.

opencode (global config lives under `~/.config/opencode/`, not `~/.opencode/`):

```
~/.config/opencode/skills/<skill-name>/       # user scope
<project>/.opencode/skills/<skill-name>/      # project scope
~/.config/opencode/agents/<agent-name>.md     # agents, user scope
<project>/.opencode/agents/<agent-name>.md    # agents, project scope
```

The host reads the frontmatter to decide when to invoke; nothing else needs configuration, except that a hidden agent also needs its launch rule in `configs/AGENTS.md`. An agent's model is set in its frontmatter (`model:`) or in `opencode.json` under `agents.<name>`; its permissions may live in the agent file or in that entry. `hidden: true` keeps an agent out of the subagent catalog while it can still be launched by name.

The live opencode config at `~/.config/opencode/` holds **copies** of this repo's skills, agents, and `configs/` files (not symlinks). After changing this repo, re-copy the changed items there.

## Keeping README in sync

`README.md` is self-contained and does not duplicate this file. When a change here affects the skill list, the layout, or the install/sync workflow, update `README.md` to match.

## Verifying changes

There is no test suite. Verification is by inspection:

- `find skills agents -type f | sort` — check the file tree is intact.
- `grep -rn "^Status:" skills/ agents/` — should return nothing. Markdown files start with a `#` title, not a `Status:` header.
- `grep -n "^---$" skills/*/SKILL.md` — confirm every SKILL.md has YAML frontmatter (two `---` lines).
- `grep -n "^---$" agents/*.md` — confirm every agent file has YAML frontmatter (two `---` lines).
- Read each `SKILL.md` and agent file end-to-end before considering it ready.
