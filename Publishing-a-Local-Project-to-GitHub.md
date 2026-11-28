\# Question 5 – Publishing a Local Project to GitHub



\*\*Level:\*\* Medium



\## Problem Statement



Karthik has been building a library management app on his laptop. His local repository `library-app` already has three commits on the main branch. He has created an empty repository on GitHub at `git@github.com:karthik/library-app.git` and wants to upload his work.



\## Step 1: Connect the Local Repository to GitHub



```bash

git remote add origin git@github.com:karthik/library-app.git

```



This command adds the GitHub repository as a remote named `origin`.



\## Step 2: Push the Main Branch and Set Upstream



```bash

git push -u origin main

```



This command pushes the local main branch and its three commits to GitHub. The `-u` option sets the upstream tracking branch as `origin/main`.



After setting the upstream branch, future `git push` and `git pull` commands can be used without specifying the remote and branch names.



\## Step 3: Verify the Remote Connection



```bash

git remote -v

```



This command displays the configured remote repositories for fetching and pushing.



\## Complete Solution



```bash

git remote add origin git@github.com:karthik/library-app.git

git push -u origin main

git remote -v

```



\## Expected Output



\- The local repository is connected to GitHub using the remote name `origin`.

\- All three commits are pushed to the GitHub main branch.

\- The local main branch tracks `origin/main`.

\- The remote list displays the fetch and push URLs.



\## Conclusion



The `git remote add` command connects a local repository to GitHub. The `git push -u origin main` command uploads commits and sets the upstream branch. The `git remote -v` command verifies the remote connection.

