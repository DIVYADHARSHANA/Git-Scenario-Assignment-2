# Question 20 – Release Week: Feature Branch to Production

## Problem Statement

A team of three developers is preparing a release of their invoicing system. The invoice feature must be developed on a separate feature branch and delivered to the `main` branch.

While development is in progress, a teammate pushes a change to `main` that modifies the same lines in `invoice.c`. When the feature branch integrates the latest changes from `main`, Git reports a merge conflict.

The team wants to resolve the conflict, merge the feature into `main` with a visible merge commit, and delete the completed feature branch locally and remotely.

## Objective

Create a feature branch, commit the invoice changes, integrate the latest remote `main` changes, resolve the conflict, merge the feature into `main` using a merge commit, push the changes, and delete the feature branch locally and remotely.

## Step 1: Create and Switch to the Feature Branch

```bash
git switch -c feature/invoice
```

This command creates a new branch named `feature/invoice` and switches to it.

The invoice feature can now be developed independently without directly modifying `main`.

## Step 2: Stage and Commit the Invoice Changes

After editing and saving `invoice.c`, run:

```bash
git add invoice.c
git commit -m "Add invoice generation"
```

- `git add invoice.c` stages the invoice source file.
- `git commit` saves the staged changes in the local repository.

This creates a commit containing the invoice feature.

## Step 3: Fetch the Latest Remote Changes

```bash
git fetch origin
```

This command downloads the latest commits and branch information from the remote repository without changing the current working branch.

The latest remote `main` changes are now available through `origin/main`.

## Step 4: Merge the Latest Remote Main into the Feature Branch

Make sure you are still on `feature/invoice`, then run:

```bash
git merge origin/main
```

This command attempts to merge the latest remote `main` changes into the current feature branch.

Since both branches modified the same lines in `invoice.c`, Git reports a merge conflict and pauses the merge process.

## Step 5: Resolve the Conflict in invoice.c

Open `invoice.c` in a code editor and locate the conflicting section.

Git may display conflict markers similar to the following:

```c
<<<<<<< HEAD
/* Invoice feature changes */
=======
/* Teammate's latest main branch changes */
>>>>>>> origin/main
```

Manually edit the conflicting section to combine both developers' changes correctly.

Make sure to:

- Preserve the invoice feature functionality.
- Include the teammate's latest changes.
- Ensure the combined code is valid C code.
- Remove all conflict markers: `<<<<<<<`, `=======`, and `>>>>>>>`.
- Save the file.

The final code should contain both sets of required changes without duplicating or breaking existing functionality.

## Step 6: Stage the Resolved File and Complete the Merge

After resolving and saving `invoice.c`, run:

```bash
git add invoice.c
```

This stages the resolved file and marks the conflict as resolved.

Verify that no unresolved conflicts remain:

```bash
git diff --name-only --diff-filter=U
```

Expected output: No output.

Now complete the merge:

```bash
git commit -m "Merge origin/main into feature/invoice"
```

This creates a merge commit on `feature/invoice`, combining the latest remote `main` changes with the invoice feature.

## Step 7: Push the Feature Branch to Remote

```bash
git push -u origin feature/invoice
```

This command publishes the feature branch to the remote repository and sets up upstream tracking.

## Step 8: Switch to the Main Branch

```bash
git switch main
```

This command switches from `feature/invoice` to the local `main` branch.

## Step 9: Update Local Main with the Latest Remote Changes

```bash
git pull --ff-only origin main
```

This command fetches and integrates the latest remote `main` changes into the local `main` branch.

The `--ff-only` option allows the update only when it can be completed using a fast-forward. It prevents Git from creating an unexpected merge commit.

## Step 10: Merge the Feature with a Visible Merge Commit

```bash
git merge --no-ff -m "Merge feature/invoice into main" feature/invoice
```

This merges `feature/invoice` into `main`.

The `--no-ff` option ensures that Git creates a separate merge commit even when a fast-forward merge would be possible.

This preserves the feature branch's integration history and makes the merge visible in the commit graph.

## Step 11: Push the Updated Main Branch

```bash
git push origin main
```

This command publishes the updated `main` branch, including the invoice feature and its merge commit, to the remote repository.

## Step 12: Delete the Local Feature Branch

After confirming that the feature has been successfully merged into `main`, run:

```bash
git branch -d feature/invoice
```

This safely deletes the local `feature/invoice` branch because its changes have already been merged.

## Step 13: Delete the Remote Feature Branch

```bash
git push origin --delete feature/invoice
```

This command deletes the completed `feature/invoice` branch from the remote repository.

## Complete Solution

First, create the feature branch and commit the invoice changes:

```bash
git switch -c feature/invoice
git add invoice.c
git commit -m "Add invoice generation"
```

Fetch and merge the latest remote `main`:

```bash
git fetch origin
git merge origin/main
```

Resolve the conflict in `invoice.c`, preserve both developers' changes, remove the conflict markers, and save the file.

Then complete the merge:

```bash
git add invoice.c
git diff --name-only --diff-filter=U
git commit -m "Merge origin/main into feature/invoice"
```

Push the feature branch and merge it into `main`:

```bash
git push -u origin feature/invoice
git switch main
git pull --ff-only origin main
git merge --no-ff -m "Merge feature/invoice into main" feature/invoice
git push origin main
```

Finally, delete the completed feature branch:

```bash
git branch -d feature/invoice
git push origin --delete feature/invoice
```

## Expected Output

- The invoice feature is committed on the `feature/invoice` branch.
- The latest remote `main` changes are integrated into the feature branch.
- The conflict in `invoice.c` is resolved while preserving both developers' changes.
- No unresolved merge conflicts remain.
- The feature is merged into `main` with a visible merge commit.
- The updated `main` branch is successfully pushed to the remote repository.
- The `feature/invoice` branch is deleted locally and remotely.

## Result

Successfully developed and integrated the invoice feature into the `main` branch, resolved the merge conflict, created a visible merge commit, pushed the completed release, and deleted the feature branch locally and remotely.

## Conclusion

Feature branches allow developers to work independently. Fetching and merging the latest remote changes helps integrate teammates' work. Resolving conflicts carefully prevents loss of code changes. The `--no-ff` option creates a visible merge commit, while deleting completed feature branches keeps the repository organized.
