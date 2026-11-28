\# Question 16 – Cancelling a Risky Merge



\## Problem Statement



A developer starts merging `feature/payment` into `main`, and Git reports conflicts in three files. The team lead announces that the payment feature is not ready for release and must not be merged. The developer has not edited any of the conflicted files.



\## Objective



List the conflicted files, cancel the merge, and verify that the working directory is clean.



\## Step 1: List Only the Conflicted Files



```bash

git diff --name-only --diff-filter=U

```



Expected output:



```text

cart.c

payment.c

orders.c

```



This command displays only files that are currently in an unresolved conflict.



\## Step 2: Cancel the Merge



```bash

git merge --abort

```



This command cancels the merge in progress and attempts to restore the repository to its state before the merge started.



\## Step 3: Verify the Working Directory



```bash

git status

```



Expected output:



```text

On branch main

nothing to commit, working tree clean

```



\## Complete Solution



```bash

git diff --name-only --diff-filter=U

git merge --abort

git status

```



\## Expected Output



The merge is cancelled, `main` returns to its earlier state, and the working directory is clean.



\## Result



Successfully cancelled the risky merge without completing the payment feature merge.



\## Conclusion



The `git merge --abort` command cancels a merge that is currently in progress and returns the repository to its pre-merge state.

