\# Question 13 – Merging a Finished Feature in a Straight Line



\## Problem Statement



The search feature is finished. Since Anitha created `feature/search` from `main`, nobody has committed anything new to `main`. The team lead wants the history to stay a single straight line with no extra merge commit.



\## Objective



Switch to `main`, merge `feature/search` using fast-forward only, and display the commit history as a one-line graph to verify the result.



\## Repository State



| Branch | Commits (Oldest to Newest) |

|---|---|

| `main` | C1, C2 |

| `feature/search` | C1, C2, C3, C4 |



\## Step 1: Switch to the Main Branch



```bash

git switch main

```



This command switches the current branch to `main`.



\## Step 2: Merge the Feature Branch Using Fast-Forward Only



```bash

git merge --ff-only feature/search

```



This command merges `feature/search` into `main` only if a fast-forward merge is possible.



Since `main` has no new commits after the feature branch was created, Git moves the `main` branch pointer forward to C4 without creating an extra merge commit.



If a fast-forward merge is not possible, Git refuses to perform the merge.



\## Step 3: Display the Commit History



```bash

git log --oneline --graph --all

```



This command displays the commit history in a compact graph format, including all branches.



\## Complete Solution



```bash

git switch main

git merge --ff-only feature/search

git log --oneline --graph --all

```



\## Expected Output



The merge completes successfully without creating an extra merge commit.



The commit history appears as a single straight line:



```text

\* C4

\* C3

\* C2

\* C1

```



\## Result



Successfully switched to the `main` branch and merged `feature/search` using a fast-forward-only merge. The `main` branch now points to C4, and the commit history remains a single straight line without an additional merge commit.



\## Conclusion



The `git switch main` command switches to the main branch. The `git merge --ff-only` command allows only fast-forward merges, preventing unnecessary merge commits. The `git log --oneline --graph --all` command displays the commit history in a compact graphical format.

