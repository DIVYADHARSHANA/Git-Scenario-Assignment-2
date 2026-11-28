\# Question 12 – Renaming and Cleaning Up Branches



\## Problem Statement



A developer created a branch named `featur/login` by mistake, and it contains the login work.



Another branch, `feature/signup`, was merged into `main` last week and is no longer needed. Both branches exist locally, and `feature/signup` was also pushed to `origin`.



\## Objective



Write the Git commands to rename `featur/login` to `feature/login`, safely delete the local `feature/signup` branch, and delete `feature/signup` from the remote repository `origin`.



\## Assumption



The current branch is `main`, and the working directory is clean.



\## Step 1: Rename the Local Branch



```bash

git branch -m featur/login feature/login

```



This command renames the local branch from `featur/login` to `feature/login` without losing its commits or work.



\## Step 2: Safely Delete the Local Branch



```bash

git branch -d feature/signup

```



This command safely deletes the local `feature/signup` branch only if it has been fully merged.



If the branch is not fully merged, Git refuses to delete it, helping prevent accidental loss of unmerged work.



\## Step 3: Delete the Remote Branch



```bash

git push origin --delete feature/signup

```



This command deletes the `feature/signup` branch from the remote repository named `origin`.



\## Complete Solution



```bash

git branch -m featur/login feature/login

git branch -d feature/signup

git push origin --delete feature/signup

```



\## Step 4: Verify the Branches



```bash

git branch

git branch -r

```



\- `git branch` displays the local branches.

\- `git branch -r` displays the remote-tracking branches.



\## Expected Output



Local branches:



```text

\* main

&#x20; feature/login

```



Remote branches should no longer include:



```text

origin/feature/signup

```



\## Result



Successfully renamed `featur/login` to `feature/login`, safely deleted the fully merged local `feature/signup` branch, and deleted `feature/signup` from the remote repository `origin`.



\## Conclusion



The `git branch -m` command renames a local branch. The `git branch -d` command safely deletes a fully merged local branch, and `git push origin --delete` removes a branch from the remote repository.

