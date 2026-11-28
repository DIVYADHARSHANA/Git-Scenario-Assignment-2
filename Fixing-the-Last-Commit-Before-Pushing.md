\# Question 10 – Fixing the Last Commit Before Pushing



\## Problem



Sneha committed her login page with the message `Add loginn page`. She forgot to include `login.css` and noticed a spelling mistake in the commit message. The commit has not been pushed yet.



\## Solution



\### 1. Add the missing CSS file to staging



```bash

git add login.css

```



\### 2. Amend the previous commit with the corrected message



```bash

git commit --amend -m "Add login page"

```



This command adds the staged `login.css` file to the previous commit and corrects its commit message without creating a new commit.



\### 3. Verify the latest commit



```bash

git log --oneline

```



To verify that `login.css` is included:



```bash

git show --stat HEAD

```



\## Expected Output



The latest commit will have the message:



```text

Add login page

```



The history will show only one commit above the previous commit:



```text

<new-hash> Add login page

9f8e7d6 Add database connection

```



The latest commit contains `login.css`.



\## Why should we avoid amending an already pushed commit?



Amending a pushed commit rewrites Git history and changes its commit ID. This can cause problems for teammates who have already pulled the original commit, leading to synchronization issues and conflicts.

