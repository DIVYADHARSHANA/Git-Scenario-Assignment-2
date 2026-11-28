# Question 1 – Starting Version Control for a Billing Project

## Problem Statement

Meera is a first-year student building a billing program in C. Her project folder `billing-app` contains three files, but the folder is not yet under version control. She wants Git to start tracking the project.

## Objective

Initialize a Git repository inside `billing-app` using `main` as the initial branch and check the repository status.

## Commands Executed

```bash
mkdir billing-app
cd billing-app

type nul > billing.c
type nul > utils.c
type nul > README.md

git init -b main
git status
```

## Explanation

1. `mkdir billing-app` – Creates a new project folder named `billing-app`.
2. `cd billing-app` – Navigates into the `billing-app` folder.
3. `type nul > billing.c` – Creates an empty C file named `billing.c`.
4. `type nul > utils.c` – Creates an empty C file named `utils.c`.
5. `type nul > README.md` – Creates an empty README file.
6. `git init -b main` – Initializes a new Git repository with `main` as the initial branch.
7. `git status` – Displays the current repository status.

## Expected Output

After running `git status`, all three files should appear under **Untracked files**:

```text
Untracked files:
  billing.c
  utils.c
  README.md
```

The files are untracked because they have not yet been added to the Git staging area.

## Result

Successfully initialized a Git repository inside the `billing-app` folder with `main` as the initial branch. Verified the repository status and confirmed that `billing.c`, `utils.c`, and `README.md` are listed as
