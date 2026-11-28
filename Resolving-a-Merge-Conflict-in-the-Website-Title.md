\# Question 15 – Resolving a Merge Conflict in the Website Title



\## Problem Statement



Vikram changed the page title in `index.html` directly on `main`. At the same time, Lakshmi changed the same line on her branch `feature/footer`. Git reports a conflict when Vikram tries to merge her branch.



The final agreed title is `TechSoft Student Portal`.



\## Objective



Start the merge, identify conflicted files, resolve the conflict, and complete the merge.



\## Step 1: Start the Merge



```bash

git merge feature/footer

```



This command attempts to merge the `feature/footer` branch into the current `main` branch.



\## Step 2: List the Conflicted Files



```bash

git diff --name-only --diff-filter=U

```



This command lists only files that are currently in an unresolved conflict.



Expected output:



```text

index.html

```



\## Step 3: Resolve the Conflict in index.html



Open `index.html` and replace the conflicting section with the agreed final content:



```html

<title>TechSoft Student Portal</title>

```



Remove all conflict markers such as `<<<<<<<`, `=======`, and `>>>>>>>`.



\## Step 4: Mark the File as Resolved



```bash

git add index.html

```



This command stages the resolved file.



\## Step 5: Complete the Merge



```bash

git commit -m "Resolve website title merge conflict"

```



This creates the merge commit and completes the merge.



\## Complete Solution



```bash

git merge feature/footer

git diff --name-only --diff-filter=U

```



After editing and saving `index.html`:



```bash

git add index.html

git commit -m "Resolve website title merge conflict"

```



\## Expected Output



The conflict markers are removed, and `index.html` contains:



```html

<title>TechSoft Student Portal</title>

```



The merge is completed successfully with a merge commit.



\## Result



Successfully resolved the conflict in `index.html` and completed the merge.



\## Conclusion



The `git diff --name-only --diff-filter=U` command identifies unresolved files. The `git add` command marks the resolved file, and `git commit` completes the merge.

