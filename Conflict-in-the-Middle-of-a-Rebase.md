\# Question 18 – Conflict in the Middle of a Rebase



\## Problem Statement



Ishita is rebasing `feature/discount` onto `main`. Git stops with a conflict in `pricing.c` because `main` changed the discount to 10 and her branch changed it to 15.



The business team confirms that the correct final discount is 15.



\## Objective



Resolve the conflict, continue the rebase, and provide the command to abort the rebase if necessary.



\## Step 1: Resolve the Conflict in pricing.c



Open `pricing.c` and replace the conflicting section with:



```c id="d9k2mf"

\#define DISCOUNT\_RATE 15

```



Remove all conflict markers such as `<<<<<<<`, `=======`, and `>>>>>>>`.



\## Step 2: Mark the File as Resolved



```bash id="v7p3nx"

git add pricing.c

```



This command stages the resolved file.



\## Step 3: Continue the Rebase



```bash id="m2q8wj"

git rebase --continue

```



This command tells Git to continue replaying the remaining commits after resolving the conflict.



\## Step 4: Abort the Rebase if Necessary



If Ishita decides to cancel the entire rebase, she can use:



```bash id="k5z1bc"

git rebase --abort

```



This command returns the branch to its state before the rebase started.



\## Complete Solution



After resolving and saving `pricing.c`:



```bash id="n8f4qa"

git add pricing.c

git rebase --continue

```



To cancel instead:



```bash id="w3j6he"

git rebase --abort

```



\## Expected Output



The `pricing.c` file contains:



```c id="p6x2mv"

\#define DISCOUNT\_RATE 15

```



The rebase finishes successfully, placing the feature branch on top of the latest `main`.



\## Result



Successfully resolved the rebase conflict and continued the rebase.



\## Conclusion



The `git add` command marks the conflict as resolved. The `git rebase --continue` command continues the rebase, while `git rebase --abort` cancels it.

