# aqr-ai-coding

Custom AI-coding skills, a read-only `acceptance` subagent, and two ready-to-install OpenCode setups: one for coding work and one for research.

## 1. Setups

Both setups install the same `configs/AGENTS.md` and can use the third-party skills in [`skills/vendor/common.md`](skills/vendor/common.md). They differ in plugin, behavior, and how OpenCode is launched. The two session plugins overlap, so use one at a time.

### 1.1 Coding

For code work on a developer machine. OpenCode runs in the CLI through a wrapper in standalone mode (`opencode --standalone`), so the wrapper's environment carries the vendor keys and the per-role model IDs.

| From | To | Notes |
| - | - | - |
| `configs/coding/opencode.json` | `~/.config/opencode/opencode.json` | The `plugins` array enables `superpowers`. |
| `configs/coding/behavior.md` | `~/.config/opencode/behavior.md` | Git workflow for code: integrate into `dev`, task branches, merge only when asked. The config lists it under `instructions`. |
| `configs/coding/opencode-wrapper` | `~/.local/bin/<name>` | Fill in the API keys and `OC_*` values, then `chmod +x`. Start OpenCode with it. |
| `configs/AGENTS.md` | `~/.config/opencode/AGENTS.md` | Shared primary-agent instructions. |
| `skills/custom/*` | `~/.config/opencode/skills/<skill-name>/` | Drop the `custom/` level. |
| `agents/acceptance.md` | `~/.config/opencode/agents/acceptance.md` | Add the `acceptance` model entry and set `OC_BIG_MODEL`, as described under [Installing](#4-installing). |
| `skills/vendor/common.md` | — | Install the third-party skills you want, as its sections describe. |

### 1.2 Research

For literature search, reading, and evidence synthesis. This setup is deliberately lightweight: no custom skills. It still installs the `acceptance` agent. OpenCode runs inside a Docker container as a service, not in standalone CLI mode, and callers use the v2 HTTP API (`opencode serve`).

| From | To | Notes |
| - | - | - |
| `configs/research/opencode.json` | `<container>~/.config/opencode/opencode.json` | The `plugins` array enables `opencode-planning-with-files`. Copy that plugin's companion skill `planning-with-files` from the same package into `<container>~/.config/opencode/skills/`. |
| `configs/research/behavior.md` | `<container>~/.config/opencode/behavior.md` | Git workflow for research: commit everything to `master`, quietly, with no remote and no long-lived branches. The config lists it under `instructions`. |
| `configs/AGENTS.md` | `<container>~/.config/opencode/AGENTS.md` | Shared primary-agent instructions. |
| `agents/acceptance.md` | `<container>~/.config/opencode/agents/acceptance.md` | Add the `acceptance` model entry and set `OC_BIG_MODEL`, as described under [Installing](#5-installing). |
| `configs/research/opencode-env` | `~/.config/opencode/opencode-env` | Copy it as is, fill in the values, and pass it with `docker run --env-file` or Compose `env_file:`. It holds keys; keep it out of the repository. |
| `skills/vendor/common.md` | — | Install the research skills you want, as its sections describe. |

Start the service in the container with `opencode serve --hostname 0.0.0.0 --port 4096`, then call the v2 API on that port. Do not use the coding wrapper or `--standalone` here. Do not install `skills/custom/*` in this setup.

The two `opencode.json` files duplicate the provider, model, and permission blocks. When you change one, change the other to match. The research config has no MCP servers.

## 2. Skills

- `aqr-code-pattern` — Universal code quality principles plus opinionated repo layout defaults, frontend architecture patterns, and stack style defaults for code, tests, and notebooks.
- `aqr-design-system` — Applying an existing design system: designing pure HTML+CSS mockups, building new UI, restyling pages, or auditing design consistency.
- `aqr-doc-pattern` — Repository documentation layout for code projects, content checklists for engineering docs, and Markdown conventions.
- `aqr-project-principle` — Working principles that define the quality bar for project work: what good work looks like, not a fixed workflow.
- `aqr-cleanup` — Manual-only cleanup pass over a code project. Thorough mode checks code/doc consistency, addresses code problems and quality risks, flags design-level complexity, and verifies fixes; quick mode fixes only typos, stale references, and simple inconsistencies.

All five skills are doc only — no executable code. `aqr-cleanup` is manual-only
(invoked by name); the other four are auto-invocable.

## 3. Agent

[`acceptance`](agents/acceptance.md) checks finished work against the complete request and the primary agent’s report. It uses `OC_BIG_MODEL` and runs at the end of every autonomous request or when the user explicitly requests an acceptance check. It reports a verdict without editing. See the [acceptance check rules](configs/AGENTS.md#acceptance-check).

## 4. Layout

```
skills/custom/<skill-name>/   # this repo's own skills
  SKILL.md                    # skill definition
  reference/                  # explanatory docs loaded on demand
skills/vendor/common.md       # third-party skills worth installing (doc, not a skill)
agents/<agent-name>.md        # subagent definition
configs/                      # opencode v2 config, managed here and copied into the host
  AGENTS.md                   # shared primary-agent instructions: execution modes, tool order, delegation, acceptance check
  coding/
    opencode.json             # coding config: superpowers plugin, behavior.md
    behavior.md               # coding git workflow: dev branch and merge rules
    opencode-wrapper          # launcher template for ~/.local/bin: sets vendor keys and OC_* models, runs opencode --standalone
  research/
    opencode.json             # research config: planning-with-files plugin, acceptance agent
    behavior.md               # research git workflow: auto-commit to master, quietly, local only
    opencode-env              # env-file template for the container service
```

## 5. Installing

Copy the item verbatim into the host's location:

```
# opencode v2 (config uses v2 fields: permissions, plugins, instructions, providers, mcp.servers; global config under ~/.config/opencode/, not ~/.opencode/)
~/.config/opencode/skills/<skill-name>/            # copy skills/custom/<skill-name> here
~/.config/opencode/agents/<agent-name>.md          # agents, user scope
<project>/.opencode/agents/<agent-name>.md         # agents, project scope
```

To install `acceptance`, include its model entry from the setup's `opencode.json` and its dispatch rules from `configs/AGENTS.md`. Set `OC_BIG_MODEL` in the OpenCode server’s environment. When syncing a previous installation, remove any retired agent definitions and model entries. The live configuration holds copies, so repository changes do not update it automatically.

`opencode.json` references `~/.config/opencode/machine.md` for machine-specific instructions. That file is intentionally outside this repo — each machine keeps its own, and OpenCode silently skips it when absent. Each setup's `behavior.md` is referenced the same way.

## 6. Editing

Match the conventions of existing files: skill, agent, and README documents start with a `#` title, instruction fragments in `configs/` start with a `##` section heading, and reference docs use numbered headings and `-` bullets with no `---` separators. Verify changes by inspection — the file tree is intact, every `SKILL.md` and agent file has YAML frontmatter (two `---` lines), no file starts with a `Status:` header, and every reference listed in a `SKILL.md` exists. Keep the skill split non-overlapping when adding content.

## 7. References

External sources adapted by these skills:

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (M. Nygard, 2011) — the Architecture Decision Record format adapted in `aqr-doc-pattern`'s decision-record criteria.
- [architecture-decision-record](https://github.com/joelparkerhenderson/architecture-decision-record) (J. P. Henderson) — ADR templates and writing guidance.
- [Presentational and Container Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) (D. Abramov) — the presentational/container distinction adapted in `aqr-code-pattern/reference/frontend/architecture.md` §1.3.
- [Software Architecture skill](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/development/software-architecture/SKILL.md) (claude-code-templates) — the library-first / NIH guidance and code-quality rules adapted in `aqr-code-pattern`.
