# Question 2 – Configuring Identity and Making the First Commit

Problem Statement

Arjun has installed Git on a new laptop and created a repository for his college website. The project contains two files: index.html and style.css.

Git does not know his name and email address. He needs to configure his identity globally, stage both files, and create the first commit.


## Step 1: Configure Git Username Globally

```bash
git config --global user.name "Arjun Kumar"
```

This command sets Arjun Kumar as the username for all Git repositories on the computer.

## Step 2: Configure Git Email Globally

```bash
git config --global user.email "arjun@example.com"
```

This command sets Arjun's email address globally.

## Step 3: Stage Both Files

```bash
git add index.html style.css
```

This command stages both files for the next commit.

## Step 4: Create the First Commit

```bash
git commit -m "Add initial landing page"
```

This command creates a commit with the specified message.

## Complete Solution

```bash
git config --global user.name "Arjun Kumar"
git config --global user.email "arjun@example.com"
git add index.html style.css
git commit -m "Add initial landing page"
```

## Expected Output

- One commit is created.
- Both `index.html` and `style.css` are included.
- Commit message: Add initial landing page.
- Author: Arjun Kumar.
- Email: arjun@example.com.

## Conclusion

Git identity is configured globally. Both project files are staged and committed with the correct author details.
