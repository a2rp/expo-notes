# Chapter 123 - Back Up Projects and Use Git for Team Work

Git records project history and helps a team collaborate safely. A remote repository is also a backup of committed work, but it is not a substitute for protecting secrets or storing essential external credentials securely.

## 1. Check project status

```bash
git status
git log --oneline -5
```

Status shows changed, staged, and untracked files. Review it before committing or pulling so you know what belongs to your work.

## 2. Make focused commits

```bash
git add chapters/chapter-123-back-up-projects-and-use-git-for-team-work.md
git commit -m "Complete chapter 123 on Git collaboration"
```

Stage only the files related to the change. A clear commit message explains the result. Avoid committing generated artifacts, secrets, or unrelated local settings.

## 3. Push and pull

```bash
git push origin main
git pull --rebase origin main
```

Use the branch and workflow approved by the team. Pull before beginning work when others may have pushed changes. If the remote has advanced, integrate carefully rather than overwriting someone else's commit.

## 4. Use branches and pull requests

For shared projects, create a short-lived feature branch, commit focused work, push it, and open a pull request for review. Resolve feedback and merge according to team policy. Direct pushes to a protected main branch may be blocked.

## 5. Resolve merge conflicts

When two changes edit the same lines, Git marks conflict sections. Read both versions, decide the intended combined result, remove conflict markers, run relevant checks, and commit the resolution. Do not blindly choose “ours” or “theirs” without understanding the content.

## 6. Back up and protect the repository

- Push important commits to the remote.
- Protect main with review/check rules when the team needs it.
- Keep secrets out of Git history and rotate any exposed values.
- Back up signing credentials in a separate protected system.
- Use tags/releases to identify shipped versions.

## 7. Avoid destructive history changes

Before force pushing, deleting a branch, or resetting files, verify who else uses that history and preserve a backup. Prefer revert commits for published shared changes. Never force-push to a shared branch unless the team has explicitly agreed.

## Exercises with answers

### Exercise 1

**Question:** What should you check before committing?

**Answer:** `git status` and the staged diff, ensuring only intended files are included and no secrets are present.

### Exercise 2

**Question:** What is a good way to integrate changes in a shared repository?

**Answer:** Use a feature branch and pull request with review, unless team policy specifies another flow.

### Exercise 3

**Question:** Does deleting a secret from the latest commit erase it from history?

**Answer:** No. Rotate/revoke the secret and follow a history cleanup process if required.

### Exercise 4

**Question:** What should a conflict resolution do?

**Answer:** Preserve the intended combination of both changes, remove markers, verify behavior, then commit the resolution.

## Coding challenge: safe team sync

**Task:** Write a sequence to inspect work, integrate latest `main`, commit a chapter file, and push a feature branch.

**Solved answer:**

```bash
git status
git switch -c docs/chapter-update
git fetch origin
git rebase origin/main
git add chapters/chapter-file.md
git diff --cached
git commit -m "Complete chapter notes"
git push -u origin docs/chapter-update
```

If a rebase conflict occurs, resolve it carefully, run checks, then continue with `git rebase --continue`. Do not push until the resulting diff is reviewed.

## Key takeaways

- Use status and diffs to understand exactly what you are committing.
- Push commits to maintain a remote project history and backup.
- Use branches/reviews for shared work and resolve conflicts intentionally.
- Never store secrets in Git; use protected credential storage and rotate leaks.

## References

- [GitHub documentation](https://docs.github.com/en/get-started/using-git/about-git)
