# Question 6 – Push Rejected: Syncing with Teammates

## Problem Statement

Two developers share the `main` branch of a payroll project. Sneha committed a change locally and ran `git push`, but Git rejected it because a teammate had already pushed new commits. Sneha wants to review the teammate's changes before combining them with her own work.

## Step 1: Download the Latest Remote Changes

```bash
git fetch origin
```

This command downloads the latest changes from the remote repository without merging them into the local branch.

## Step 2: Review the Teammate's Commits

```bash
git log main..origin/main --oneline
```

This command displays commits that exist on the remote `origin/main` branch but are not present on the local `main` branch.

## Step 3: Merge the Remote Changes

```bash
git merge origin/main
```

This command merges the remote changes into the current local `main` branch while preserving Sneha's local commit.

If a merge conflict occurs, Sneha must resolve the conflicts, stage the corrected files, and complete the merge before pushing.

## Step 4: Push the Combined Changes

```bash
git push origin main
```

This command pushes the combined local changes to the remote `main` branch.

## Complete Solution

```bash
git fetch origin
git log main..origin/main --oneline
git merge origin/main
git push origin main
```

## Expected Output

- The latest remote changes are downloaded.
- The teammate's commits are displayed for review.
- Remote changes are merged into the local `main` branch.
- Both Sneha's commit and her teammate's commits are available on the remote `main` branch.
- The push completes successfully if there are no unresolved conflicts or new remote changes.

## Conclusion

The `git fetch` command downloads remote changes without merging them. The `git log` command helps review remote commits. The `git merge` command combines the remote changes with local work, and `git push` uploads the combined result to the remote repository.</WritingBlock
