# aqr-ai-coding

Custom AI-coding skills and a read-only `acceptance` subagent. Install only the items you need, at user or project scope.

## Skills

- `aqr-code-pattern` — Universal code quality principles plus opinionated repo layout defaults, frontend architecture patterns, and stack style defaults for code, tests, and notebooks.
- `aqr-design-system` — Applying an existing design system: designing pure HTML+CSS mockups, building new UI, restyling pages, or auditing design consistency.
- `aqr-doc-pattern` — Repository documentation layout for code projects, content checklists for engineering docs, and Markdown conventions.
- `aqr-project-principle` — Working principles that define the quality bar for project work: what good work looks like, not a fixed workflow.
- `aqr-cleanup` — Manual-only cleanup pass over a code project. Thorough mode checks code/doc consistency, addresses code problems and quality risks, flags design-level complexity, and verifies fixes; quick mode fixes only typos, stale references, and simple inconsistencies.

All five skills are doc only — no executable code. `aqr-cleanup` is manual-only
(invoked by name); the other four are auto-invocable.

## Agents

[`acceptance`](agents/acceptance.md) checks finished work against the complete request and the primary agent’s report. It uses `OC_BIG_MODEL` and runs at the end of every autonomous request or when the user explicitly requests an acceptance check. It reports a verdict without editing. See the [acceptance check rules](configs/AGENTS.md#acceptance-check).

## Layout

```
skills/<skill-name>/
  SKILL.md              # skill definition
  reference/            # explanatory docs loaded on demand
skills/recommended.md   # third-party skills worth installing (doc, not a skill)
agents/<agent-name>.md  # subagent definition
configs/                # opencode v2 global config, managed here and copied into ~/.config/opencode/
  AGENTS.md             # primary-agent instructions: execution modes, git workflow, tool order, delegation, acceptance check
  opencode.json         # agents' model bindings ({env:OC_*}), providers, permissions, plugins
  opencode-wrapper      # launcher template for ~/.local/bin: sets vendor API keys and OC_MAIN/SMALL/BIG_MODEL
```

## Installing

Copy the item verbatim into the host's location:

```
# opencode v2 (config uses v2 fields: permissions, plugins, instructions, providers, mcp.servers; global config under ~/.config/opencode/, not ~/.opencode/)
~/.config/opencode/skills/<skill-name>/       # user scope
<project>/.opencode/skills/<skill-name>/      # project scope
~/.config/opencode/agents/<agent-name>.md     # agents, user scope
<project>/.opencode/agents/<agent-name>.md    # agents, project scope
```

To install `acceptance`, include its model entry from `configs/opencode.json` and its dispatch rules from `configs/AGENTS.md`. Set `OC_BIG_MODEL` in the OpenCode server’s environment. When syncing a previous installation, remove any retired agent definitions and model entries. The live configuration holds copies, so repository changes do not update it automatically.

`opencode.json` references `~/.config/opencode/machine.md` for machine-specific instructions. That file is intentionally outside this repo — each machine keeps its own, and OpenCode silently skips it when absent.

## Editing

Match the conventions of existing files: markdown starts with a `#` title, reference docs use numbered headings and `-` bullets with no `---` separators. Verify changes by inspection — the file tree is intact, every `SKILL.md` and agent file has YAML frontmatter (two `---` lines), no file starts with a `Status:` header, and every reference listed in a `SKILL.md` exists. Keep the skill split non-overlapping when adding content.

## References

External sources adapted by these skills:

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (M. Nygard, 2011) — the Architecture Decision Record format adapted in `aqr-doc-pattern`'s decision-record criteria.
- [architecture-decision-record](https://github.com/joelparkerhenderson/architecture-decision-record) (J. P. Henderson) — ADR templates and writing guidance.
- [Presentational and Container Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) (D. Abramov) — the presentational/container distinction adapted in `aqr-code-pattern/reference/frontend/architecture.md` §1.3.
- [Software Architecture skill](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/development/software-architecture/SKILL.md) (claude-code-templates) — the library-first / NIH guidance and code-quality rules adapted in `aqr-code-pattern`.
