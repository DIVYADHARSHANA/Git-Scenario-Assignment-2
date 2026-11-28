\# Question 9 – Moving from HTTPS to SSH



\## Problem

Rahul is using HTTPS to connect to GitHub and is repeatedly asked for credentials. GitHub does not accept account passwords for Git operations. He needs to configure SSH authentication.



\## Solution



\### 1. Generate an SSH key

```bash

ssh-keygen -t ed25519 -C "rahul@example.com"

```



Press Enter to save the key in the default location.



\### 2. Start the SSH agent

```bash

eval "$(ssh-agent -s)"

```



\### 3. Add the private key to the SSH agent

```bash

ssh-add \~/.ssh/id\_ed25519

```



\### 4. Display the public key

```bash

cat \~/.ssh/id\_ed25519.pub

```



Copy the displayed public key and add it to GitHub:



GitHub → Settings → SSH and GPG keys → New SSH key.



\### 5. Test SSH authentication

```bash

ssh -T git@github.com

```



Expected output:

```text

Hi Rahul! You've successfully authenticated, but GitHub does not provide shell access.

```



\### 6. Change the remote URL from HTTPS to SSH

```bash

git remote set-url origin git@github.com:rahul/payroll.git

```



\### 7. Verify the remote URL

```bash

git remote -v

```



Expected output:

```text

origin  git@github.com:rahul/payroll.git (fetch)

origin  git@github.com:rahul/payroll.git (push)

```



\## Explanation

SSH authentication allows Rahul to connect to GitHub securely using an SSH key instead of entering credentials repeatedly. After adding the public key to GitHub and changing the remote URL, Git operations can use SSH authentication.

