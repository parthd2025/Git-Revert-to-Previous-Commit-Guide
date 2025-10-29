# Git: Revert to Previous Commit Guide

This guide explains how to revert your Git repository to a previous working version using commit hashes.

## Prerequisites

- Git installed on your system
- Access to the repository (local or cloned)
- Permission to force push (if updating remote)

---

## Method 1: Permanently Revert (Delete Recent Commits)

Use this method when you want to **permanently remove** all commits after a specific point.

### Step 1: View Commit History

```bash
git log
```

This displays the commit history with hash codes and commit messages.

### Step 2: Copy the Target Hash

Identify and copy the hash of the commit you want to revert to.

**Example hash:**
```
f6c224210bff88612f21d61713cb0908ee3e11fb
```

### Step 3: Checkout to That Commit

```bash
git checkout <hash>
```

**Example:**
```bash
git checkout f6c224210bff88612f21d61713cb0908ee3e11fb
```

### Step 4: Verify Status

```bash
git status
```

Check that you're in a "detached HEAD" state at the desired commit.

### Step 5: Force Push to Update Remote

⚠️ **Warning:** This will permanently delete all commits after the selected hash.

```bash
git push origin HEAD:main --force
```

Replace `main` with your branch name if different (e.g., `master`, `develop`).

---

## Method 2: Temporarily Jump to Specific Commit

Use this method when you want to **view or test** a specific commit without deleting history.

### Steps

1. **View commit history:**
   ```bash
   git log
   ```

2. **Checkout to specific commit:**
   ```bash
   git checkout <hash>
   ```

   **Example:**
   ```bash
   git checkout 10ad870ce4395cf61c728b8f9c5b1f8f5004921e
   ```

3. **View the code at that point in time**

   Your working directory now reflects the state at that commit.

4. **Return to main branch:**
   ```bash
   git checkout main
   ```

---

## Important Notes

### Detached HEAD State

When you checkout a specific commit, Git enters a "detached HEAD" state. This means:
- You're not on any branch
- Any new commits made here will be lost unless you create a branch
- Use `git checkout <branch-name>` to return to a branch

### Force Push Considerations

⚠️ **Before using `--force`:**
- Communicate with your team
- Ensure no one else is working on affected commits
- Consider creating a backup branch first:
  ```bash
  git branch backup-branch
  ```

### Alternative: Create a New Branch from Old Commit

If you want to preserve history while working from an old commit:

```bash
git checkout <hash>
git checkout -b new-branch-name
```

---

## Quick Reference

| Command | Purpose |
|---------|---------|
| `git log` | View commit history |
| `git log --oneline` | View compact commit history |
| `git checkout <hash>` | Jump to specific commit |
| `git checkout <branch>` | Return to branch |
| `git push origin HEAD:main --force` | Force update remote branch |
| `git reflog` | View all HEAD movements (recovery tool) |

---

## Recovery

If you accidentally force-pushed and need to recover:

1. **Find the lost commit:**
   ```bash
   git reflog
   ```

2. **Reset to the lost commit:**
   ```bash
   git reset --hard <hash>
   ```

3. **Force push again (if needed):**
   ```bash
   git push origin HEAD:main --force
   ```

---

## Best Practices

✅ **Do:**
- Review commits before force pushing
- Communicate with team members
- Create backup branches for important work
- Use `git reflog` as a safety net

❌ **Don't:**
- Force push to shared branches without coordination
- Use force push on public/production branches without good reason
- Forget to pull latest changes before reverting

---

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [Understanding Git Reset, Checkout, and Revert](https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting)
- [Git Reflog Guide](https://www.atlassian.com/git/tutorials/rewriting-history/git-reflog)