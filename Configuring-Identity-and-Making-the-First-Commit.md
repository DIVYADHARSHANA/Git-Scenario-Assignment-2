\# Question 2 – Configuring Identity and Making the First Commit



\*\*Level:\*\* Easy



\## Git Commands



\### 1. Configure username globally

```bash

git config --global user.name "Arjun Kumar"

```



\### 2. Configure email globally

```bash

git config --global user.email "arjun@example.com"

```



\### 3. Stage both files

```bash

git add index.html style.css

```



\### 4. Create the first commit

```bash

git commit -m "Add initial landing page"

```



\## Explanation



\- `git config --global user.name` sets the username for all repositories on the computer.

\- `git config --global user.email` sets the email globally.

\- `git add` stages both project files.

\- `git commit` creates a commit with the specified message.



\## Expected Output



One commit containing `index.html` and `style.css`, with author Arjun Kumar and email arjun@example.com.

