# aqr-ai-coding

Custom AI-coding skills and agents — three pattern skills (code patterns, design system, doc patterns), one cross-cutting working-principles skill, one manual-only cleanup skill, and one manual-only acceptance subagent. Source repository — install by copying the relevant directory into the host's skills or agents location (user or project scope), then point the agent at it from the project's `AGENTS.md`. Universal-floor items typically go at user scope; taste-based items at project scope, only in projects that want them.

## Skills

- `aqr-code-pattern` — Universal code quality principles plus opinionated repo layout defaults, frontend architecture patterns, and stack style defaults for code, tests, and notebooks.
- `aqr-design-system` — Applying an existing design system: designing pure HTML+CSS mockups, building new UI, restyling pages, or auditing design consistency.
- `aqr-doc-pattern` — The recommended docs layout (one blueprint for code repos — system and library; noncode projects are out of scope) plus content criteria for common documentation types and markdown style defaults.
- `aqr-project-principle` — Working principles that define the quality bar for project work: what good work looks like, not a fixed workflow.
- `aqr-cleanup` — Manual-only cleanup pass over a code project. Thorough mode checks code/doc consistency, addresses code problems and quality risks, flags design-level complexity, and verifies fixes; quick mode fixes only typos, stale references, and simple inconsistencies.

All five skills are doc only — no executable code. `aqr-cleanup` is manual-only
(invoked by name); the other four are auto-invocable.

## Agents

A focused subagent installed into the host's agents location. The host agent invokes a visible agent when its `description` matches the task. A hidden agent is launched only by name, when the user names it.

- `acceptance` — Acceptance check of the main agent's report against the requirement: the user's words, or the spec or design document that holds it. The main agent writes the report first (the result, each requirement item with how it was checked, its decisions) and passes it. The agent believes those checks and does not run them again. It finds what is not implemented or not checked, judges whether the result and the decisions are reasonable, tries a few corner cases, and for a web UI takes a few screenshots and clicks a few buttons. It reports `PASS` or `FAIL`. Hidden from the subagent catalog, so the main agent launches it by name only when the user names it: once when the user asks only for a check, or before a task or an autonomous run is reported as done, with at most 3 runs on `FAIL`. It does not edit. It returns `CLARIFY` when the brief lacks the requirement, the report or the location of the work. The rule for when the main agent launches it is in `configs/AGENTS.md`, section "Acceptance check".

## Layout

```
skills/<skill-name>/
  SKILL.md              # skill definition
  reference/            # explanatory docs loaded on demand
skills/recommended.md   # third-party skills worth installing (doc, not a skill)
agents/<agent-name>.md  # subagent definition
configs/                # opencode v2 global config, managed here and copied into ~/.config/opencode/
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

The host reads each file's frontmatter to decide when to invoke; nothing else needs configuration, except for the hidden `acceptance` agent: it also needs its launch rule, the section "Acceptance check" in `configs/AGENTS.md`. After changing this repo, re-copy changed items into `~/.config/opencode/` — the live config holds copies, not symlinks.

`opencode.json` references `~/.config/opencode/machine.md` for machine-specific instructions. That file is intentionally outside this repo — each machine keeps its own, and OpenCode silently skips it when absent.

## Editing

Match the conventions of existing files: markdown starts with a `#` title, reference docs use numbered headings and `-` bullets with no `---` separators. Verify changes by inspection — the file tree is intact, every `SKILL.md` and agent file has YAML frontmatter (two `---` lines), no file starts with a `Status:` header, and every reference listed in a `SKILL.md` exists. Keep the skill split non-overlapping when adding content.

## References

External sources adapted by these skills:

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (M. Nygard, 2011) — the Architecture Decision Record format adapted in `aqr-doc-pattern`'s decision-record criteria.
- [architecture-decision-record](https://github.com/joelparkerhenderson/architecture-decision-record) (J. P. Henderson) — ADR templates and writing guidance.
- [Presentational and Container Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) (D. Abramov) — the presentational/container distinction adapted in `aqr-code-pattern/reference/frontend/architecture.md` §1.3.
- [Software Architecture skill](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/development/software-architecture/SKILL.md) (claude-code-templates) — the library-first / NIH guidance and code-quality rules adapted in `aqr-code-pattern`.
