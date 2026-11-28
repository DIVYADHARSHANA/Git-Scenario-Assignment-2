\# Question 7 – Keeping Passwords and Build Files Out of Git





\## Problem Statement



A team is building a C application. The project contains source files, a configuration file with the database password, a build folder, and log files. Only the source files should be shared. The `audit.log` file must also be tracked because auditors need it.



\## Step 1: Create the .gitignore File



The `.gitignore` file contains:



```gitignore

\# Ignore database configuration containing passwords

config.env



\# Ignore compiler build folder

build/



\# Ignore all log files

\*.log



\# Allow audit log file

!audit.log

```



\### Explanation



\- `config.env` ignores the database configuration file.

\- `build/` ignores the compiler output folder.

\- `\*.log` ignores all log files.

\- `!audit.log` allows the audit log file to be tracked.



\## Step 2: Check Git Status



```bash

git status

```



This command checks the repository status. Only `main.c`, `utils.c`, `audit.log`, and `.gitignore` should appear as untracked files.



\## Step 3: Stage the Required Files



```bash

git add main.c utils.c audit.log .gitignore

```



This command stages the source files, audit log, and `.gitignore` file.



\## Step 4: Commit the Files



```bash

git commit -m "Add source files and gitignore"

```



This command creates a commit containing all the staged files.



\## Complete Solution



\### .gitignore



```gitignore

config.env

build/

\*.log

!audit.log

```



\### Git Commands



```bash

git status

git add main.c utils.c audit.log .gitignore

git commit -m "Add source files and gitignore"

```



\## Expected Output



\- `config.env` is ignored.

\- The `build/` folder is ignored.

\- `debug.log` and `error.log` are ignored.

\- `main.c`, `utils.c`, `audit.log`, and `.gitignore` are staged and committed.

\- The commit message is `Add source files and gitignore`.



\## Conclusion



The `.gitignore` file prevents sensitive configuration files, build outputs, and unwanted log files from being tracked. The exception rule `!audit.log` allows the required audit log to be committed along with the source files.

