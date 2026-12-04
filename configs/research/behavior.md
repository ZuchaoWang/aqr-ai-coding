## Git workflow

This repository is local only: there is no remote. Commit work automatically as it happens.

- Commit to `master`; there is no branch workflow. Do not create `dev` or feature branches.
- Commit autonomously when a chunk of work is done.
- If files changed by external actors are in the working tree, commit them too, in a separate commit from your own changes.
- Never push, never add a remote, and never fetch.
- Do not mention the commit or describe it in the reply. Commit quietly and keep the reply about the work.

When multiple subagents edit the same repository together, give each its own Git worktree and merge its work back into `master`.
