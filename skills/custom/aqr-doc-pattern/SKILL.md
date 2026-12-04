---
name: aqr-doc-pattern
description: Use when organizing repository documentation, deciding where a doc belongs, writing or reviewing an engineering document such as an API contract, UI design, implementation design or runbook, or applying Markdown conventions to repository docs. Prose-only editing and scholarly writing are outside scope unless repository documentation conventions are part of the task.
disable-model-invocation: false
---

# aqr-doc-pattern

Use these defaults for where repository docs live, what an engineering document needs to cover, and how to format it in Markdown. Follow the project's established conventions first.

## 1. Documentation layout

- `README.md`: What the project is and how to get started.
- `AGENTS.md`: Instructions for agents, including project-specific tools and a directory map when useful.
- `docs/`: Detailed documentation worth keeping outside the README.

Use the [docs blueprint](reference/blueprint.md) to start or audit a docs tree for a code project, including systems and libraries. It shows where docs can go; it does not prescribe which files to create. Keep an existing layout unless reorganizing it is part of the task.

## 2. Content checklists

Choose the matching reference. Use the points that answer the reader's questions; they aren't required headings or separate files.

| Document | Reference |
| - | - |
| API contract: public symbols or endpoints, errors, and usage | [API design](reference/templates/api_design.md) |
| UI design: routes, navigation, and observable behavior | [UI design](reference/templates/ui_design.md) |
| System architecture or module design: responsibilities, state, and non-obvious flows | [Implementation](reference/templates/implementation.md) |
| Mission, status, usage scenarios, concepts, tech stack, deployment, dataset, or internal research notes | [Common repository docs](reference/content-checklists.md) |

## 3. Markdown conventions

- For longer docs, put a summary under the title and number headings that readers will reference.
- Use `-` for bullets. Separate sections with headings instead of `---` rules. Prefer lists for key–value pairs.
- Use fenced Mermaid for diagrams that should render inline and stay editable in Markdown.
- Put identifiers and commands in backticks. Use Markdown links for referenced files and `<url>` for standalone URLs.
