\# Question 14 – Merging Parallel Work with a Merge Commit



\## Problem Statement



Two developers worked in parallel. Vikram added new commits directly to `main`, while Lakshmi built a reports module in `feature/reports`. They edited different files, so no conflict is expected. The team wants the merge to be visible in the history as a separate merge commit.



\## Objective



Switch to `main`, merge `feature/reports` by always creating a merge commit, and display the commit graph.



\## Repository State



| Branch | Commits after the common ancestor C2 |

|---|---|

| `main` | C3 |

| `feature/reports` | C4, C5 |



\## Step 1: Switch to Main



```bash

git switch main

```



This command switches the current branch to `main`.



\## Step 2: Merge with a Separate Merge Commit



```bash

git merge --no-ff -m "Merge feature/reports into main" feature/reports

```



The `--no-ff` option forces Git to create a merge commit even if a fast-forward merge is possible.



The `-m` option specifies the merge commit message.



\## Step 3: Display the Commit Graph



```bash

git log --oneline --graph --all

```



This command displays the commit history in a compact graph format.



\## Complete Solution



```bash

git switch main

git merge --no-ff -m "Merge feature/reports into main" feature/reports

git log --oneline --graph --all

```



\## Expected Output



A new merge commit with two parents is created on `main`. The graph shows the two lines of work joining together.



\## Result



Successfully merged `feature/reports` into `main` using a separate merge commit.



\## Conclusion



The `--no-ff` option ensures that Git creates a merge commit, keeping the parallel development history visible.

