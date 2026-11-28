\# Question 8 – A Password Was Already Committed



\## Problem Statement



Rahul committed and pushed `config.env`, which contains a database password. Later, he added `config.env` to `.gitignore`, but Git continued tracking the file.



He needs to stop tracking the file without deleting the local copy.



\## Step 1: Remove the File from Git Tracking



```bash

git rm --cached config.env

```



This command removes `config.env` from Git tracking but keeps the file on the local computer.



\## Step 2: Commit the Change



```bash

git commit -m "Stop tracking config.env"

```



This command commits the removal of the file from Git tracking.



\## Step 3: Push the Changes



```bash

git push origin main

```



This command pushes the commit to the remote repository.



\## Complete Solution



```bash

git rm --cached config.env

git commit -m "Stop tracking config.env"

git push origin main

```



\## Explanation



Adding `config.env` to `.gitignore` alone did not stop Git from tracking it because the file had already been committed. Git continues tracking previously committed files even after they are added to `.gitignore`.



\## Security Recommendation



Rahul should immediately change or rotate the exposed database password because it has already been pushed to GitHub.



\## Expected Output



\- `config.env` is no longer tracked by Git.

\- The local `config.env` file remains on the computer.

\- The change is committed with the message `Stop tracking config.env`.

\- The commit is pushed to `origin/main`.

\- The exposed database password is changed or rotated.



\## Conclusion



The `git rm --cached` command stops tracking a file without deleting its local copy. The `.gitignore` rule prevents it from being tracked again, and the exposed password must be rotated.

