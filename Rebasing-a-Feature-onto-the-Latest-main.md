# Question 17 – Rebasing a Feature onto the Latest main

## Problem Statement

Naveen created the `feature/profile` branch from `main` two days ago. Since then, teammates have added two new commits to `main`.

The team policy requires every feature branch to be rebased onto the latest `main` before merging, so that the final commit history remains linear.

The `feature/profile` branch has not been pushed to the remote repository.

## Objective

Switch to `feature/profile`, rebase it onto the latest `main`, display the commit history, and merge it into `main` using a fast-forward merge.

## Repository State

The branches initially contain the following commits, from oldest to newest:

| Branch | Commits (Oldest to Newest) |
|---|---|
| `main` | C1, C2, C3, C4 |
| `feature/profile` | C1, C2, P1, P2 |

Here, `C3` and `C4` are the two new commits added to `main` after the feature branch was created.

## Step 1: Switch to the Feature Branch

```bash
git switch feature/profile
```

This command switches the current working branch to `feature/profile`.

## Step 2: Rebase onto the Latest Main

```bash
git rebase main
```

This command reapplies the feature branch commits on top of the latest `main` branch.

Git replays the original commits `P1` and `P2` and creates new commits `P1'` and `P2'` after `C4`.

The original feature commits are replaced by their rebased copies on the feature branch.

## Step 3: Display the Commit History

```bash
git log --oneline --graph --all
```

This command displays the commit history of all local branches in a graphical format.

After a successful rebase, the feature branch history is arranged as follows, from oldest to newest:

```text
C1
|
C2
|
C3
|
C4
|
P1'
|
P2'
```

`P1'` and `P2'` represent the new commits created by rebasing the original feature commits onto the latest `main`.

Note: The `git log` command normally displays commits in reverse chronological order, with the newest commit first.

## Step 4: Switch Back to Main

```bash
git switch main
```

This command switches the current working branch back to `main`.

## Step 5: Merge Using Fast-Forward

```bash
git merge --ff-only feature/profile
```

This command merges `feature/profile` into `main` using a fast-forward merge.

The `--ff-only` option allows the merge only if Git can move the `main` branch pointer forward without creating an additional merge commit.

Since the feature branch was successfully rebased onto `main`, a fast-forward merge is possible.

## Complete Solution

```bash
git switch feature/profile
git rebase main
git log --oneline --graph --all
git switch main
git merge --ff-only feature/profile
```

## Expected Output

The rebase completes successfully, and the feature commits are placed after the latest `main` commit.

The final history on `main`, from oldest to newest, is:

```text
C1
|
C2
|
C3
|
C4
|
P1'
|
P2'
```

The `main` branch pointer moves forward to `P2'` without creating an additional merge commit.

The final commit history remains linear.

## Result

Successfully rebased `feature/profile` onto the latest `main` branch and merged it using a fast-forward merge.

## Conclusion

The `git rebase main` command reapplies feature branch commits on top of the latest `main` branch. The `git log --oneline --graph --all` command displays the commit history. Finally, `git merge --ff-only` merges the feature branch without creating an additional merge commit, maintaining a clean and linear history.
