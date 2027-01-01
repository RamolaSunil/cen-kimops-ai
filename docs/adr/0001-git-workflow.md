# ADR 0001: Git workflow for CenKIMOps AI

- Status: Accepted
- Date: 2026-12-12

## Context
I use Git for version control and GitHub as the remote repository. I work alone
for now, but I want `main` to always stay in a working state, to keep a history
that explains why each change was made, and to practise the workflow real teams
use. I need a rule for how changes get into `main`.

## Options considered
1. Commit directly to main
2. Branches and PRs, merged with merge commits
3. Branches and PRs, merged with squash

## Decision
I chose option 3: branches and PRs, merged with squash.

- No direct commits to `main`. Every change is made on its own branch, named
  with a prefix such as `docs/`, `feat/` or `fix/`.
- Commit messages use prefixes: `feat:`, `fix:`, `docs:`, `chore:`.
- Every change goes through a pull request, even when working alone.
- PRs are merged with "Squash and merge", so each PR becomes one commit on
  `main`, and the PR title becomes its commit message.

I chose squash because it keeps the history of `main` short and readable: one
commit per change, with a clear message.

## Consequences
- `main` reads like a list of finished changes, and each commit can be
  understood or reverted on its own.
- The small intermediate commits from a branch are not kept on `main`. They
  stay visible only inside the closed PR.
- A PR for a tiny change adds a little overhead. I accept this to build the
  habit.
- After a squash, Git cannot tell the branch was merged into `main`, so
  deleting the local branch may print a warning, or need `git branch -D`.
- The "no direct commits to main" rule depends on my discipline for now. It can
  be enforced later with branch protection rules on GitHub.
