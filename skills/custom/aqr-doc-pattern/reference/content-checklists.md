# Common repository docs

Use these checklists to decide what to cover. Keep the information in an existing doc when a dedicated file would duplicate it.

## 1. Mission

- State the problem, who the project serves, what it enables, and what it replaces when relevant.
- Record what is in and out of scope, who maintains the project, and who sets priorities.

## 2. Status

- Record what is done, what is in progress, and what comes next.
- Keep dated project-level decisions with a brief reason; link to the full rationale. Keep the status current or leave it out.

## 3. Usage scenarios

- Describe the user's or library consumer's situation, goal, action, and observable result. Separate cases that need different results so each can be tested.

## 4. Concepts

- Define the terms readers need for this project and show where each appears in the UI, data, code, or public API.

## 5. Tech stack

- Record the key tools and runtimes, their versions, and where each version is pinned.
- Explain non-obvious choices and link to the toolchain configuration rather than copying it.

## 6. Deployment

- For each supported mode, show how to set it up, build it, and run it. Explain the required settings and where to obtain credentials; never include secret values.

## 7. Dataset

- Record what the data represents, its size and scope, where it came from, how to obtain or regenerate it, and its license or terms.
- Link to the schema or data dictionary. If neither exists, describe the fields, types, units, and allowed values here.
- Note known problems such as missing values, duplicates, or version drift.

## 8. Internal research notes

- State the question and takeaway up front. Link to sources for claims the decision depends on.
- Use notes for background, related work, or comparing options. Record the adopted decision and rationale in the design or decision record.
