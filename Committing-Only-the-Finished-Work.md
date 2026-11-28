\# Question 3 – Committing Only the Finished Work





\## Problem Statement



Divya is working on an attendance tool. She has finished the attendance report, but her personal file `notes.txt` contains rough ideas that she does not want in the project history yet.



\## Repository State



| File | Status |

|---|---|

| attendance.py | Modified |

| report.py | New (untracked) |

| notes.txt | Modified |



\## Step 1: Stage Only the Required Files



```bash

git add attendance.py report.py

```



This command stages only `attendance.py` and `report.py`. The `notes.txt` file remains unstaged.



\## Step 2: Commit the Staged Files



```bash

git commit -m "Add attendance report"

```



This command creates a commit containing only the staged files.



\## Step 3: Check Git Status



```bash

git status

```



This command displays the remaining changes in the working directory.



\## Complete Solution



```bash

git add attendance.py report.py

git commit -m "Add attendance report"

git status

```



\## Expected Output



\- `attendance.py` and `report.py` are included in the commit.

\- Commit message: `Add attendance report`.

\- `notes.txt` remains modified and unstaged.

\- `notes.txt` is not included in the commit.



\## Conclusion



Selective staging allows developers to commit only completed work while keeping unfinished or personal changes out of the project history.

