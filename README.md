# aqr-ai-coding

Custom AI-coding skills and agents — three pattern skills (code patterns, design system, doc patterns), one cross-cutting working-principles skill, one manual-only cleanup skill, and two specialized subagents: an independent QA reviewer and a research writer. Source repository — install by copying the relevant directory into the host's skills or agents location (user or project scope), then point the agent at it from the project's `AGENTS.md`. Universal-floor items typically go at user scope; taste-based items at project scope, only in projects that want them.

## Skills

- `aqr-code-pattern` — Universal code quality principles plus opinionated repo layout defaults, frontend architecture patterns, and stack style defaults for code, tests, and notebooks.
- `aqr-design-system` — Applying an existing design system: designing pure HTML+CSS mockups, building new UI, restyling pages, or auditing design consistency.
- `aqr-doc-pattern` — The recommended docs layout (one blueprint for code repos — system and library; noncode projects are out of scope) plus content criteria for common documentation types and markdown style defaults.
- `aqr-project-principle` — Working principles that define the quality bar for project work: what good work looks like, not a fixed workflow.
- `aqr-cleanup` — Manual-only cleanup pass over a code project. Thorough mode checks code/doc consistency, addresses code problems and quality risks, flags design-level complexity, and verifies fixes; quick mode fixes only typos, stale references, and simple inconsistencies.

All five skills are doc only — no executable code. `aqr-cleanup` is manual-only
(invoked by name); the other four are auto-invocable.

## Agents

Two additional subagents, installed into the host's agents location beside its built-in ones. The primary agent invokes a visible agent when its `description` matches the task. A hidden agent is launched by name, when the rule in `configs/AGENTS.md` says so.

- `engineering-qa` — Independent review of finished work against the requirement: the user's words, or the spec or design document that holds it. It reads the implementation, the diff, the tests and the documentation, runs what it can, checks that the documentation is clear and consistent with the code, reports findings by severity, and ends with `PASS`, `FAIL` or `BLOCKED`. It does not fix anything and does not edit. Hidden from the subagent catalog. The primary agent runs it by itself in autonomous mode, after any change in behavior and at most 3 rounds, and launches it in collaborative mode only when the user names it.

- `research-writer` — Writes and refines documents that say what the work contributes and which challenge it addresses, new or existing: research presentations, technical reports, research summaries, project proposals, project descriptions and introductions. It reads the project's sources, works out the problem, the central idea, the contributions and the evidence, and builds the narrative before it drafts. Visible in the subagent catalog; the primary agent delegates when such a document is created, revised or refined.

Both take the model of `OC_BIG_MODEL`, set in `configs/opencode.json`. The rule for the primary agent is in `configs/AGENTS.md`, section "Delegation".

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

The host reads each file's frontmatter to decide when to invoke; nothing else needs configuration, except for the hidden `engineering-qa` agent: it also needs its launch rule, the section "Delegation" in `configs/AGENTS.md`. The two subagents take their model from `OC_BIG_MODEL`, so the server's environment must hold that variable. After changing this repo, re-copy changed items into `~/.config/opencode/` — the live config holds copies, not symlinks — and remove a file there when it is removed here.

`opencode.json` references `~/.config/opencode/machine.md` for machine-specific instructions. That file is intentionally outside this repo — each machine keeps its own, and OpenCode silently skips it when absent.

## Editing

Match the conventions of existing files: markdown starts with a `#` title, reference docs use numbered headings and `-` bullets with no `---` separators. Verify changes by inspection — the file tree is intact, every `SKILL.md` and agent file has YAML frontmatter (two `---` lines), no file starts with a `Status:` header, and every reference listed in a `SKILL.md` exists. Keep the skill split non-overlapping when adding content.

## References

External sources adapted by these skills:

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (M. Nygard, 2011) — the Architecture Decision Record format adapted in `aqr-doc-pattern`'s decision-record criteria.
- [architecture-decision-record](https://github.com/joelparkerhenderson/architecture-decision-record) (J. P. Henderson) — ADR templates and writing guidance.
- [Presentational and Container Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) (D. Abramov) — the presentational/container distinction adapted in `aqr-code-pattern/reference/frontend/architecture.md` §1.3.
- [Software Architecture skill](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/development/software-architecture/SKILL.md) (claude-code-templates) — the library-first / NIH guidance and code-quality rules adapted in `aqr-code-pattern`.
