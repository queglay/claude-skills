# AGENTS.md

Instructions for automated agents committing to this repository.

- Follow [CONTRIBUTING.md](./CONTRIBUTING.md) — it is the source of truth for
  commit messages, PR titles, and enforcement (Conventional Commits, the same
  convention and validator hook as the counterpart repo).
- Enable the validator before your first commit in a fresh clone:

      git config core.hooksPath .githooks

- This repo has exactly one clone, named after it, and every skill symlink
  resolves there — never to a second clone or a branch-named worktree. That
  checkout's current branch is what agents run.
