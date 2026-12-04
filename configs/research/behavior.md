## Git workflow

This repository is local only: there is no remote. Commit everything automatically as the work progresses.

- Commit to `master`. Do not create other branches, do not use `dev`, and do not merge or rebase onto another branch.
- Run `git add -A` and commit after each meaningful change, and again at the end of any turn that changed files. Commit aggressively instead of batching work.
- Never push, never add a remote, and never fetch.
- Do not mention the commit or describe it in the reply. Commit quietly and keep the reply about the work.

Do not use Git worktrees. Subagents work in place, on the same checkout; this overrides the worktree rule in the shared instructions.
