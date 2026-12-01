# Recommended third-party skills

Third-party skills worth installing for opencode. Section 1 covers skills
that arrive through an opencode plugin; the other sections list standalone
skills grouped by tool. Install a standalone skill by copying its folder
into `~/.config/opencode/skills/`.

## 1. plugins

A plugin bundles skills with code that hooks into every session: add it to
the `plugins` array in `~/.config/opencode/opencode.json` and opencode
fetches it on its next start. The two plugins below overlap, so install at
most one. The default for this setup is superpowers.

- `superpowers` — process skills for a coding agent: brainstorm before
  building, debug systematically before fixing, test-driven development,
  write and execute plans, verify before claiming done. Add
  `"superpowers@git+https://github.com/obra/superpowers.git"` to the
  `plugins` array.
- `opencode-planning-with-files` — file-based planning for a pure research
  agent: the plan lives in files and is injected into every turn. Add
  `"opencode-planning-with-files"` to the `plugins` array and copy its
  companion skill `planning-with-files` from the same repo into
  `~/.config/opencode/skills/`.

## 2. tavily

`npm install -g @tavily/cli`; set `TAVILY_API_KEY`.

- `tavily-search` — search the web.
- `tavily-entity` — fill in a company, person, or organization record
  from authoritative web sources.

## 3. firecrawl

`npm install -g firecrawl-cli`; set `FIRECRAWL_API_KEY`.

- `firecrawl-search` — search the web.

## 4. context7

`npm install -g ctx7`; set `CONTEXT7_API_KEY`.

- `find-docs` — retrieve up-to-date documentation for a library or
  framework.

## 5. playwright

`npm install -g @playwright/cli`; no key needed. The skill is the
package's `skills/playwright-cli/` folder.

- `playwright-cli` — automate a browser.

## 6. chrome devtools

`npm install -g chrome-devtools-mcp`; no key needed. The skill is the
package's `skills/chrome-devtools-cli/` folder. Re-copy it whenever the
CLI is updated, because its command syntax may change.

- `chrome-devtools-cli` — inspect a browser in depth.

## 7. anthropic skills

https://github.com/anthropics/skills

- `docx`, `pdf`, `pptx`, `xlsx` — create and edit Office documents.
- `skill-creator` — guidance for writing new skills.

## 8. K-Dense

https://github.com/K-Dense-AI/scientific-agent-skills. No API keys are
needed, except by `research-lookup`, whose default search path requires
`PARALLEL_API_KEY`.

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

## 9. mermaid

https://github.com/Agents365-ai/365-skills, folder
`plugins/mermaid/skills/mermaid-skill`. Upstream marks it manual-only.

- `mermaid-skill` — create Mermaid diagrams with automatic layout.

## 10. writing style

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

## 11. research narrative

https://github.com/Rimagination/good-story. The skill is at the repo root;
its evals, release files and PowerShell scripts are not needed.

- `good-story` — find the story of a research project before a report or a
  presentation is written. Use it before drafting, not as proofreading at
  the end.
