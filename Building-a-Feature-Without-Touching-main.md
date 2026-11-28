\# Question 11 – Building a Feature Without Touching main



\## Problem



Anitha's team keeps the `main` branch stable. She needs to develop a search feature for the shopping app without affecting the production code.



\## Solution



\### 1. Create a new branch and switch to it



```bash

git switch -c feature/search

```



This command creates the `feature/search` branch and switches to it in a single step.



\### 2. Confirm the current branch



```bash

git branch --show-current

```



Expected output:



```text

feature/search

```



\### 3. List all local branches



```bash

git branch

```



Expected output:



```text

\* feature/search

&#x20; main

```



The `\*` symbol indicates the currently active branch.



\## Explanation



A separate feature branch allows Anitha to develop and commit the search feature without directly changing the `main` branch. Once the feature is complete and tested, it can be merged into `main`.

