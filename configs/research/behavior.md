## Git workflow

This repository is local only: there is no remote. Commit everything automatically as the work progresses.

- Commit to `master`. Do not create other branches, do not use `dev`, and do not merge or rebase onto another branch.
- Commit after a chunk of work is done. Commit aggressively instead of batching unrelated work.
- If files changed by external actors are in the working tree, commit them too, in a separate commit from your own changes.
- Never push, never add a remote, and never fetch.
- Do not mention the commit or describe it in the reply. Commit quietly and keep the reply about the work.

Do not use Git worktrees. Subagents work in place, on the same checkout; this overrides the worktree rule in the shared instructions.
