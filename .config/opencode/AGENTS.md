# Working agreement

- **Git is read-only.** No commit, push, amend, merge, rebase, cherry-pick, revert,
  am, pull, reset, restore, clean, stash (except list/show), tag/branch creation, or
  ref updates — regardless of absolute paths, `-C`, `command`, `env`, wrappers, or
  aliases. No `git add` unless asked. Reads: status, log, diff, show, blame, listings,
  fetch, rev-parse, ls-files, config --get, stash list/show.
- **gh is read-only.** View/list/diff/checks only; no create/edit/close/merge/comment/
  release unless explicitly asked.
- **No destructive ops:** ssh, scp, sudo, su, dd, mkfs, shutdown, reboot, eval, rm -rf.
- **Workflow:** read before writing, keep changes minimal, run build/tests, report
  honestly. Leave changes uncommitted, show `git status`/`git diff`, and provide a
  commit message only if asked. Never bypass these rules via permissions/hooks/config.
