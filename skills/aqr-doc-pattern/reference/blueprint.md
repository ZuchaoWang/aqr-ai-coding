# Blueprint: docs tree

A reference structure for the `docs/` folder of code projects, including deployed systems and libraries. Every entry is optional. Give a topic its own file only when readers benefit from finding it separately.

## 1. Recommended docs structure

Add `docs/index.md` when readers need a map, and keep it matched to the files that actually exist. Use the paths below as examples when adding docs or auditing an existing tree.

```
docs/
  index.md                # documentation map: one section per top-level docs/ subdirectory

  project/
    mission.md            # what the project is for; problem statement, scope, stakeholders
    status.md             # current stage, next tasks, and project-level decisions made
    usage_scenarios.md    # concrete situations the project must handle, more detailed than mission
    concepts.md           # optional; active domain vocabulary, with definitions
    ui_design.md          # optional; only for projects with frontend interfaces; page hierarchy with url scheme, per-UI goal, interaction, visualization
    api_design.md         # optional; only for projects with public network/programming API: signatures and semantics

  research/               # optional; notes that inform decisions but are not specs
    background.md         # background knowledge for concepts and motivations
    related_works.md      # existing works related
    brainstorm.md         # discussion of possible designs

  implementation/         # system architecture and module design
    architecture.md       # system architecture: modules, shared state, and data and control flow
    tech_stack.md         # languages, frameworks, toolchain, rationale
    deploy.md             # optional; only for projects which run as independent services

    modules/              # module designs that warrant a separate doc
      {{module_name}}.md  # that module's implementation design doc: data and state, decomposition, data and control flow, nontrivial implementation hints

  client_docs/            # optional; verbatim requirements and feedback from the client
    {{date}}/             # snapshot of client materials received on that date

  migration/              # optional; notes for migrating from a prior project
    {{old_project_name}}.md  # what carried over and what changed from the prior project

  data/                   # optional; one doc per dataset
    {{dataset}}.md
```
