## Git workflow

In code projects, integrate changes into `dev`. Do not commit directly to the default branch (`main` or `master`), and merge into it only when the user explicitly asks. Never create or delete it or rewrite its history. Documentation-only projects with no runnable code may commit directly to the default branch.

- Use `dev` or the repository's existing `dev-<name>` or `dev/<name>` branch. If none exists, create `dev` from the default branch.
- Commit single-commit changes directly to `dev`. For longer work, branch from `dev` as `feat/<name>` or `fix/<name>`. Once the work is verified, merge it into `dev` and delete the task branch.
- Fast-forward into `dev` when possible. Create a merge commit only if the branches have diverged.
