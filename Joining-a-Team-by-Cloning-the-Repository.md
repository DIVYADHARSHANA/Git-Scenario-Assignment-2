\# Question 4 – Joining a Team by Cloning the Repository



\## Problem Statement



Priya has joined the TechSoft team. The company stores its inventory project on GitHub at `https://github.com/techsoft/inventory-system.git`. She wants a local copy on her laptop, in a folder named `inventory` instead of the default folder name.



\## Step 1: Clone the Repository into a Custom Folder



```bash

git clone https://github.com/techsoft/inventory-system.git inventory

```



This command clones the GitHub repository into a local folder named `inventory`.



\## Step 2: Move into the Repository Folder



```bash

cd inventory

```



This command changes the current directory to the `inventory` folder.



\## Step 3: Display the Commit History



```bash

git log --oneline

```



This command displays the commit history with one line per commit, including the short commit ID and commit message.



\## Complete Solution



```bash

git clone https://github.com/techsoft/inventory-system.git inventory

cd inventory

git log --oneline

```



\## Expected Output



\- The repository is cloned successfully.

\- A local folder named `inventory` is created.

\- The terminal moves into the `inventory` folder.

\- The short commit history is displayed using one line per commit.



\## Conclusion



The `git clone` command downloads a remote repository into a local folder. The `cd` command enters the folder, and `git log --oneline` displays a compact commit history.

