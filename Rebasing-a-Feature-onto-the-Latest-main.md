\# Question 17 – Rebasing a Feature onto the Latest main



\## Problem Statement



Naveen created `feature/profile` from `main` two days ago. Since then, teammates have added two new commits to `main`. The team policy requires every feature branch to be rebased onto the latest `main` before merging, so that the final history stays linear.



The `feature/profile` branch has not been pushed anywhere.



\## Objective



Switch to `feature/profile`, rebase it onto `main`, display the commit history, and merge it into `main` using fast-forward.



\## Repository State



| Branch | Commits (Oldest to Newest) |

|---|---|

| `main` | C1, C2, C3, C4 |

| `feature/profile` | C1, C2, P1, P2 |



\## Step 1: Switch to the Feature Branch



```bash id="9n6v5e"

git switch feature/profile

```



This command switches to the feature branch.



\## Step 2: Rebase onto the Latest Main



```bash id="0gq5z3"

git rebase main

```



This command places the feature branch commits on top of the latest `main` branch.



Git replays P1 and P2 as new commits after C4.



\## Step 3: Display the Commit History



```bash id="q7f3bc"

git log --oneline --graph --all

```



The history of `feature/profile` now follows this order:



```text id="t8klm1"

P2'

P1'

C4

C3

C2

C1

```



P1' and P2' represent the rebased copies of the original commits.



\## Step 4: Switch to Main



```bash id="g9v2xk"

git switch main

```



This command switches back to the main branch.



\## Step 5: Merge Using Fast-Forward



```bash id="5m2d7a"

git merge --ff-only feature/profile

```



This moves the `main` branch pointer forward without creating an additional merge commit.



\## Complete Solution



```bash id="c4k8wf"

git switch feature/profile

git rebase main

git log --oneline --graph --all

git switch main

git merge --ff-only feature/profile

```



\## Expected Output



The final history on `main` is a single straight line:



```text id="b3n6hj"

C1

C2

C3

C4

P1'

P2'

```



\## Result



Successfully rebased `feature/profile` onto the latest `main` and merged it using fast-forward.



\## Conclusion



The `git rebase main` command places feature commits on top of the latest main branch. The `git merge --ff-only` command ensures a straight-line history without an additional merge commit.

