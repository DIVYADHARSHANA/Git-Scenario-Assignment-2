\# Question 19 – Merge or Rebase on a Shared Branch?



\## Problem Statement



The branch `feature/api` was pushed to `origin`, and two teammates, Arun and Kavya, have already pulled it and are committing to it. Meanwhile, `main` has moved ahead.



A developer suggests rebasing `feature/api` onto `main` and force-pushing to get a cleaner history.



\## Objective



Choose between merge and rebase, justify the decision, and write the commands to bring the latest `main` into `feature/api` and share the result.



\## Decision: Choose Merge



Merge is the safer choice because `feature/api` is already shared by multiple developers. Rebasing and force-pushing would rewrite the branch history and could disrupt commits that teammates have already pulled.



A merge preserves the existing shared commit history and allows everyone to continue working safely.



\## Step 1: Fetch the Latest Remote Changes



```bash id="m8q2vz"

git fetch origin

```



This command downloads the latest commits and updates the remote-tracking branches.



\## Step 2: Merge the Latest Main into feature/api



```bash id="p5w7nx"

git merge origin/main

```



This command brings the latest changes from remote `main` into the current `feature/api` branch.



\## Step 3: Push the Updated Feature Branch



```bash id="k3j9bc"

git push origin feature/api

```



This command shares the updated branch with the team.



\## Complete Solution



```bash id="r6x4mh"

git fetch origin

git merge origin/main

git push origin feature/api

```



\## Expected Output



The latest `main` changes are merged into `feature/api`, and the updated branch is pushed to `origin` without rewriting existing shared commits.



\## Result



Successfully integrated the latest main changes into the shared feature branch using merge.



\## Conclusion



Merge is preferred over rebase for a shared branch because it preserves existing commit history and avoids rewriting commits already used by teammates. No force push is required.

