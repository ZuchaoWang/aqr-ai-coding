# AGENTS.md

This file is for contributors to this repository. `configs/AGENTS.md` is the installable global instruction file for OpenCode, and `configs/<scenario>/behavior.md` holds the git rules for each setup.

## Repository purpose

This repository holds custom AI-coding skills and agents. Skills give the host agent reusable guidance. Agents are subagents dispatched for specific tasks.

Skills and agents in this repository ship documentation only, not executable code.

## Design principles

- **Keep definitions portable.** Skill and agent files must not name this repository or assume its layout or install paths. A skill may link to reference files within its own directory.
- **Keep definitions independent.** Skills and agents must not name, invoke, or depend on one another. `AGENTS.md` may name both and say when to use them together. Put shared rules for the primary agent in `configs/AGENTS.md`, and scenario-specific rules in that scenario's `behavior.md`.
- **Separate selection from instructions.** Use frontmatter to say what the skill or agent is for and when to choose it. An agent's description can also state limits specific to its dispatch or follow-up. Use the body to say what to do and what to return.
- **Configure models outside agent files.** Set `agents.<name>.model` in the setup's `opencode.json` under `configs/` using an environment reference such as `{env:OC_BIG_MODEL}`. Do not set `model:` or pin a provider or model ID in an agent file.
- **Limit permissions to the task.** A reviewer that only reports findings should not have file-editing tools. If it can use a shell, its instructions must also forbid writing through the shell.

## Setup decisions

- Two setups share one instruction file: `configs/coding/` for code work and `configs/research/` for research. Each holds a complete `opencode.json` and a `behavior.md`.
- Plugins are set in each setup's `opencode.json`. There is no `plugins/` folder, and the two session plugins overlap, so one setup is active at a time.
- Custom skills live in `skills/custom/`; `skills/vendor/common.md` lists third-party skills only, not plugins.
- `configs/AGENTS.md` holds the rules both setups share. Git rules are scenario-specific and live in that setup's `behavior.md`, which the config loads through `instructions`; `AGENTS.md` stays neutral.
- Coding is launched through `configs/coding/opencode-wrapper`, installed as `opencode-<name>`. Standalone mode is a detail of that file, not the README.
- Research is a container service driven through the v2 HTTP API, and its config has no MCP servers. README destinations for it are container paths backed by bind mounts. The env file is a template named `opencode-env`; per-service launch and env provisioning belong to the deployment, not this repo.
- Both setups install `acceptance`. A request stops after five checks, and the report lists only failures, each with a location.
- README covers the scenarios and their install tables only. It does not repeat the installing or editing rules that live here.
- The two `opencode.json` files duplicate the provider, model, and permission blocks; keep them in sync.

## Layout

```
skills/custom/
  <skill-name>/
    SKILL.md                  # skill definition: YAML frontmatter + body
    reference/                # explanatory docs loaded on demand; subfolders allowed
skills/vendor/common.md       # third-party skills worth installing (doc, not a skill)
agents/<agent-name>.md        # subagent definition: YAML frontmatter + body
configs/
  AGENTS.md                   # shared opencode global instructions
  <scenario>/                 # coding or research
    opencode.json             # complete config for that setup, including its plugin
    behavior.md               # git rules for that setup, listed under instructions
    opencode-wrapper          # coding only: launcher template for the CLI
    opencode-env              # research only: env-file template for the container service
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

`mode: subagent` lets the host dispatch the agent. `hidden: true` keeps it out of the subagent catalog but lets the primary agent call it by name. An `effect: deny` rule on the `edit` action removes file-editing tools, not shell access.

## Skills and agents currently in this repo

See `README.md` — it is the single source for the skill and agent lists, their descriptions, and the auto-invocable vs manual-only split.

## Conventions inside skill and agent files

- Markdown files start with a top-level heading (`# Title`).
- Reference docs use numbered headings and `-` bullets. No `---` horizontal separators.

## Editing skills

When editing a skill:

1. Read the existing `SKILL.md` first to understand the skill's scope and invocation policy.
2. Match the conventions of existing files in the same skill (numbered headings, `-` bullets, no `---`, no `Status:` header).
3. Cross-check the split: `aqr-code-pattern` covers code quality, project layout, frontend architecture, and stack styles; `aqr-design-system` covers design-system application; `aqr-doc-pattern` covers docs layout, doc content, and doc formatting; `aqr-project-principle` covers working standards only; `aqr-cleanup` is an on-demand action, not a standing criterion. None of the standing criteria should overlap.
4. If a reference change affects invocation behavior, update `SKILL.md` accordingly.

## Editing agents

When editing an agent:

1. Read the existing agent file first to understand its scope, mode, and permissions.
2. Keep the `description` accurate — the host uses it to decide when to dispatch the agent.
3. If a change affects when or how the primary agent dispatches a hidden agent, update its rule in `configs/AGENTS.md` too.

## Installing skills and agents

These are opt-in. Skills that state a universal floor are typically installed at user scope; taste-based skills at project scope, only in projects that want them. Copy or symlink each item verbatim into the host's location.

opencode (global config lives under `~/.config/opencode/`, not `~/.opencode/`):

```
~/.config/opencode/skills/<skill-name>/       # copy skills/custom/<skill-name> here
~/.config/opencode/agents/<agent-name>.md     # agents, user scope
<project>/.opencode/agents/<agent-name>.md    # agents, project scope
```

When installing an agent, include its model entry and set the environment variable it references. If the agent is hidden, include its dispatch rule from `configs/AGENTS.md`.

The live OpenCode config at `~/.config/opencode/` holds copies, not symlinks. To update that installation, re-copy the changed items.

## Keeping README in sync

`README.md` is self-contained and does not duplicate this file. When a change here affects the skill list, the layout, or the install/sync workflow, update `README.md` to match.

## Verifying changes

There is no test suite. Verification is by inspection:

- `find skills agents configs -type f | sort` — check the file tree is intact.
- `grep -rn "^Status:" skills/ agents/ configs/` — should return nothing. Markdown files start with a `#` title, not a `Status:` header.
- `grep -n "^---$" skills/custom/*/SKILL.md` — confirm every SKILL.md has YAML frontmatter (two `---` lines).
- `grep -n "^---$" agents/*.md` — confirm every agent file has YAML frontmatter (two `---` lines).
- Check changed definitions for repository references, cross-references to other skills or agents, and model settings outside `configs/*/opencode.json`.
- Read each changed `SKILL.md` and agent file end to end before considering it ready.
