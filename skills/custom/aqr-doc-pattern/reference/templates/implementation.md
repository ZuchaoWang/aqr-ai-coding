# System architecture and module design

Use this checklist for both system architecture and module design. Start from the agreed interface, whether defined in the API contract or by the parent module. Describe how the system or module is implemented at a high level. Class- and function-level detail lives in code.

## 1. Purpose

A reviewer can understand the design without reading code. Describe each child by its role and contract. The child's internals belong in code or in its own design doc if it has one.

## 2. Content

- **Summary** — what this design covers and explicitly what it does not.
- **Data and state** — each state structure this unit owns, in detail: its type, an explanation (what it is for), and how it persists. Include when the unit persists or shares state.
- **Decomposition** — only for a unit with child modules. For each child module: its name, role, and boundaries, and the interface the parent uses — what it receives, returns, and guarantees, as a conceptual contract (no signature lists). State the composition — which children use or contain which; the child module is the deepest documented level.
- **Data and control flow** — how data and control move through the unit at runtime, along the composition above: the request path — through which children, in what order; concurrency, failure and retry paths. Include when the flow is complex; describe it in prose first, and diagram when prose alone is not clear.
- **Nontrivial implementation hints** — only what an implementer could not infer from the predefined interface and the content above:
  - Key algorithms — a well-known algorithm or pattern → name it; otherwise brief pseudocode; trivial → nothing.
  - Key decisions — decision records, one per entry: what was chosen, alternatives considered, why.
  - End-to-end tests — the flows verified end to end: for each, the entry point, the expected outcome, and how it is exercised (e.g. via API or a browser). Unit-test design lives in code.
  - Gotchas — concurrency, caching, or failure behavior that would surprise an implementer.

## 3. Frontend app variations

For a frontend app or module, adapt section 2:

- **Data and state** — state which state is globally managed (the store: its slices, what each holds, and who reads each) and which is per component.
- **Decomposition** — states the component tree: the hierarchy down to component level, a one-line role for each component; the component is the leaf, with no per-component state, data-fetching, or event-handler breakdowns.
- **Testing** — the end-to-end tests take two forms for a frontend: a textual test that compares the dynamic HTML, and a visual test that compares screenshots or performs visual QA.

## 4. Constraints

- Trivial implementation detail — including unit-test design — lives in code.
- No code inventories — no file lists and no method or function names, whether of internals or of children; a child's contract is stated conceptually, not as a signature list.
- Explain implementation choices a reader could not infer from the interface. Leave routine implementation details in code.
