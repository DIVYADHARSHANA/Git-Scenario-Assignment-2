

\# Q1 – Starting Version Control for a Billing Project



\## Objective

Initialize a Git repository inside billing-app using main as the initial branch and check the repository status.



\## Commands Executed



```bash

mkdir billing-app

cd billing-app



type nul > billing.c

type nul > utils.c

type nul > README.md



git init -b main

git status

```



\## Explanation



1\. `mkdir billing-app` – Creates the project folder.

2\. `cd billing-app` – Navigates into the folder.

3\. `type nul > billing.c` – Creates an empty C file.

4\. `type nul > utils.c` – Creates another C file.

5\. `type nul > README.md` – Creates a README file.

6\. `git init -b main` – Initializes Git with main as the initial branch.

7\. `git status` – Displays the repository status.



\## Expected Output



All three files appear as untracked:



\- billing.c

\- utils.c

\- README.md



\## Result



Successfully initialized a Git repository with main as the initial branch and verified all three files as untracked.



