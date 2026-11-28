# Question 15 – Resolving a Merge Conflict in the Website Title

## Problem Statement

Vikram changed the page title in `index.html` directly on the `main` branch. At the same time, Lakshmi changed the same line on her branch, `feature/footer`.

When Vikram tries to merge Lakshmi's branch into `main`, Git reports a merge conflict because both branches modified the same line.

The final agreed title is **TechSoft Student Portal**.

## Objective

Start the merge, identify the conflicted files, resolve the conflict in `index.html`, and complete the merge successfully.

## Step 1: Start the Merge

First, make sure you are on the `main` branch. Then start merging `feature/footer` into `main`.

```bash
git switch main
git merge feature/footer
```

The `git switch main` command switches to the `main` branch.

The `git merge feature/footer` command attempts to merge the changes from `feature/footer` into the current `main` branch.

Since both branches modified the same line in `index.html`, Git reports a merge conflict and pauses the merge process.

## Step 2: Identify the Conflicted Files

Run the following command to list all files that have unresolved merge conflicts.

```bash
git diff --name-only --diff-filter=U
```

**Expected Output:**

```text
index.html
```

This command displays only the files that are currently in an unresolved conflict.

## Step 3: Resolve the Conflict in index.html

Open `index.html` in a code editor and locate the conflicting section.

Git may display conflict markers similar to the following:

```html
<<<<<<< HEAD
<title>Old Website Title</title>
=======
<title>Student Portal</title>
>>>>>>> feature/footer
```

Replace the entire conflicting section with the agreed final title:

```html
<title>TechSoft Student Portal</title>
```

Make sure to:
- Remove all conflict markers: `<<<<<<<`, `=======`, and `>>>>>>>`.
- Keep the remaining HTML content unchanged.
- Save the `index.html` file.

## Step 4: Mark the Conflict as Resolved

After resolving and saving the file, run:

```bash
git add index.html
```

This command stages the resolved file and informs Git that the conflict has been resolved.

## Step 5: Verify the Resolution

Run the following command:

```bash
git diff --name-only --diff-filter=U
```

**Expected Output:**

No output.

This confirms that there are no remaining unresolved merge conflicts.

## Step 6: Complete the Merge

Once all conflicts are resolved and staged, complete the merge by creating a merge commit.

```bash
git commit -m "Resolve website title merge conflict"
```

This command creates a merge commit and completes the merge process.

## Complete Solution

```bash
git switch main
git merge feature/footer
git diff --name-only --diff-filter=U
```

After resolving and saving `index.html`:

```bash
git add index.html
git diff --name-only --diff-filter=U
git commit -m "Resolve website title merge conflict"
```

## Expected Output

The merge conflict is resolved successfully.

The final title in `index.html` is:

```html
<title>TechSoft Student Portal</title>
```

There are no remaining unresolved conflicts, and Git creates a merge commit successfully.

## Result

Successfully identified and resolved the merge conflict in `index.html` and completed the merge of the `feature/footer` branch into the `main` branch.

## Conclusion

The `git merge` command starts the merging process. The `git diff --name-only --diff-filter=U` command identifies files with unresolved conflicts. After manually resolving the conflict, `git add` marks the file as resolved, and `git commit` completes the merge successfully.
