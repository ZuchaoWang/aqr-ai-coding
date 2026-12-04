# Recommended third-party skills

Third-party skills worth installing for opencode, grouped by tool. Session
plugins are not listed here: each scenario's `opencode.json` sets its own
plugin. Install a standalone skill by copying its folder into
`~/.config/opencode/skills/`.

## 1. tavily

`npm install -g @tavily/cli`; set `TAVILY_API_KEY`.

- `tavily-search` — search the web.
- `tavily-entity` — fill in a company, person, or organization record
  from authoritative web sources.

## 2. firecrawl

`npm install -g firecrawl-cli`; set `FIRECRAWL_API_KEY`.

- `firecrawl-search` — search the web.

## 3. context7

`npm install -g ctx7`; set `CONTEXT7_API_KEY`.

- `find-docs` — retrieve up-to-date documentation for a library or
  framework.

## 4. playwright

`npm install -g @playwright/cli`; no key needed. The skill is the
package's `skills/playwright-cli/` folder.

- `playwright-cli` — automate a browser.

## 5. chrome devtools

`npm install -g chrome-devtools-mcp`; no key needed. The package provides
the `chrome-devtools` command. The skill is its
`skills/chrome-devtools-cli/` folder; re-copy it whenever the package is
updated, because its command syntax may change. The separate
`chrome-devtools-cli` npm package is a different tool and is not the one
the skill uses.

- `chrome-devtools-cli` — inspect a browser in depth.

## 6. anthropic skills

https://github.com/anthropics/skills

- `docx`, `pdf`, `pptx`, `xlsx` — create and edit Office documents.
- `skill-creator` — guidance for writing new skills.

## 7. K-Dense

<https://github.com/K-Dense-AI/scientific-agent-skills>.

Skip `PARALLEL_API_KEY` and `OPENROUTER_API_KEY` for this setup.

- `paper-lookup`, `research-lookup` — find scientific papers and compile
  current scholarly evidence for a research question.
- `literature-review` — conduct a comprehensive literature review.
- `scientific-critical-thinking`, `peer-review`, `scholar-evaluation` —
  evaluate scientific claims and evidence, review papers and manuscripts,
  and assess scholarly works.
- `hypothesis-generation`, `experimental-design` — develop testable
  research hypotheses and design rigorous experiments.
- `scientific-writing`, `citation-management` — write academic papers and
  manage references and citations.
- `statistical-analysis` — perform statistical analysis and interpret
  results.
- `scientific-slides`, `scientific-visualization`, `scientific-schematics`
  — create research presentations, publication-quality figures, and
  scientific diagrams.
- `markitdown` — convert PDFs and other documents into Markdown.

## 8. mermaid

https://github.com/Agents365-ai/365-skills, folder
`plugins/mermaid/skills/mermaid-skill`. Upstream marks it manual-only.

- `mermaid-skill` — create Mermaid diagrams with automatic layout.

## 9. writing style

- `zh-tech-writing` — write or revise Chinese technical documents so they
  read like a senior engineer wrote them.
  https://github.com/leter/zh-tech-writing, folder `skills/zh-tech-writing/`.
  Optional: when the `autocorrect` CLI is on PATH, the skill runs
  `autocorrect --fix` after writing.
- `talk-like-a-human` — make everything else an agent writes, in Chinese
  or English, read plainly and accurately.
  https://github.com/caredhieacid/talk-like-a-human, folder
  `talk-like-a-human/`. Do not run upstream's `install.py`; it targets
  Claude Code, Codex, and Gemini CLI, not opencode.

## 10. research narrative

https://github.com/Rimagination/good-story. The skill is at the repo root;
its evals, release files and PowerShell scripts are not needed.

- `good-story` — find the story of a research project before a report or a
  presentation is written. Use it before drafting, not as proofreading at
  the end.
