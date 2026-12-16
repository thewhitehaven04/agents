---
name: Git branches
description: Git branch naming and push rules — use before creating or renaming a branch, or before every `git push`.
---

# Branches

A branch name is `<prefix>/<TASK-ID>`: a prefix, a slash, then the Jira task ID of the
task — `feature/TT-3729`, `fix/TT-3325`, `hotfix/TT-3662`. No bare task ID, no
`feature-TT-3729`, no description glued to the ID.

- Prefixes: `feature/` new functionality, `fix/` regular bug fix, `hotfix/` urgent fix
  on top of a release branch, `refactor/` no behaviour change, `review/` reviewing
  someone else's branch. Long-lived branches (`master`, `main`, `release/*`) are never
  renamed.
- **Before every `git push`**, check the name with `git branch --show-current` and fix a
  non-matching one with `git branch -m <prefix>/<TASK-ID>`. If the branch is already on
  the remote, the rename needs the new name pushed and the old one deleted — say so and
  wait for an explicit command instead of rewriting the remote.
- No Jira key at hand means no push: stop and ask for it.
- **If I explicitly name a branch, that wins.** A branch I asked for by its exact name is
  pushed as-is; do not rename it to satisfy the rule, and do not refuse the push. Say once
  that it breaks the convention and proceed on my command.
