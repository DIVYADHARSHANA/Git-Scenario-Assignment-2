\# Question 20 – Release Week: Feature Branch to Production



\## Problem Statement



A team of three is preparing a release of their invoicing system. The invoice feature must be developed on its own branch and delivered to `main`.



While working, a teammate pushes a change to `main` that edits the same lines of `invoice.c`. A conflict occurs. The team wants the feature merged with a visible merge commit, and the finished branch removed afterwards.



\## Objective



Create a feature branch, commit the invoice changes, integrate the latest remote main, resolve the conflict, merge the feature into main with a merge commit, and delete the feature branch locally and remotely.



\## Step 1: Create and Switch to the Feature Branch



```bash id="n1x5qa"

git switch -c feature/invoice

```



This command creates the `feature/invoice` branch and switches to it.



\## Step 2: Stage and Commit the Invoice Changes



After editing and saving `invoice.c`:



```bash id="p4z8wb"

git add invoice.c

git commit -m "Add invoice generation"

```



This creates a commit containing the invoice feature.



\## Step 3: Fetch the Latest Remote Changes



```bash id="k7m2vd"

git fetch origin

```



This command downloads the latest changes from the remote repository.



\## Step 4: Merge the Latest Main into the Feature Branch



```bash id="q3w6hc"

git merge origin/main

```



Git attempts to merge the latest remote main changes into `feature/invoice`.



Since both branches changed the same lines in `invoice.c`, Git reports a merge conflict.



\## Step 5: Resolve the Conflict in invoice.c



Open `invoice.c` and manually edit the conflicting section.



Keep both the teammate's changes and the invoice feature changes in the final content. Make sure the combined code is valid and remove all conflict markers.



Save the file.



\## Step 6: Stage the Resolved File and Complete the Merge



```bash id="b5j9nf"

git add invoice.c

git commit -m "Merge origin/main into feature/invoice"

```



This marks the conflict as resolved and completes the merge with a merge commit.



\## Step 7: Push the Feature Branch



```bash id="v2c7xm"

git push -u origin feature/invoice

```



This publishes the feature branch to the remote repository.



\## Step 8: Switch to Main



```bash id="h6k3za"

git switch main

```



This command switches to the main branch.



\## Step 9: Update Local Main with the Latest Remote Main



```bash id="d8q4wp"

git pull --ff-only origin main

```



This updates local `main` with the latest remote changes without creating a merge commit.



\## Step 10: Merge the Feature with a Visible Merge Commit



```bash id="m3v7yc"

git merge --no-ff -m "Merge feature/invoice into main" feature/invoice

```



The `--no-ff` option ensures that Git creates a separate merge commit.



\## Step 11: Push Main to the Remote Repository



```bash id="x9b2kf"

git push origin main

```



This publishes the completed merge to the remote main branch.



\## Step 12: Delete the Local Feature Branch



```bash id="c4n8jh"

git branch -d feature/invoice

```



This safely deletes the local feature branch after it has been merged.



\## Step 13: Delete the Remote Feature Branch



```bash id="w6p3qa"

git push origin --delete feature/invoice

```



This deletes the feature branch from the remote repository.



\## Complete Solution



```bash id="f7m2bx"

git switch -c feature/invoice

git add invoice.c

git commit -m "Add invoice generation"

git fetch origin

git merge origin/main

```



Resolve the conflict in `invoice.c`, keep both changes, save the file, and then run:



```bash id="z5k9wd"

git add invoice.c

git commit -m "Merge origin/main into feature/invoice"

git push -u origin feature/invoice

git switch main

git pull --ff-only origin main

git merge --no-ff -m "Merge feature/invoice into main" feature/invoice

git push origin main

git branch -d feature/invoice

git push origin --delete feature/invoice

```



\## Expected Output



\- The invoice feature is committed on `feature/invoice`.

\- The conflict in `invoice.c` is resolved while keeping both changes.

\- The latest remote main changes are included.

\- The invoice feature is merged into `main` with a visible merge commit.

\- The updated `main` branch is pushed to `origin`.

\- The `feature/invoice` branch is deleted locally and remotely.



\## Result



Successfully integrated the invoice feature into `main`, resolved the merge conflict, created a visible merge commit, and removed the completed feature branch.



\## Conclusion



Feature branches help developers work independently. Fetching and merging the latest main changes helps integrate teammates' work. Resolving conflicts carefully, using `--no-ff`, and deleting completed branches keeps the release workflow organized.

