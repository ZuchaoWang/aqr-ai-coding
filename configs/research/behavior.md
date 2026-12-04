## Git workflow

This repository is local only: there is no remote. Commit work automatically as it happens.

- Work on `master` and commit directly to it. There is no `dev` or feature-branch workflow.
- The one exception is parallel subagents: when several subagents edit the same repository together, give each its own Git worktree on a branch off `master`, and merge its work back into `master` when it is done.
- Commit autonomously when a chunk of work is done.
- If files changed by external actors are in the working tree, commit them too, in a separate commit from your own changes.
- Never push, never add a remote, and never fetch.
- Do not mention the commit or describe it in the reply. Commit quietly and keep the reply about the work.
