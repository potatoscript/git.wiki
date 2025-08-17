## **Step 1: Check for existing SSH keys**

Open Git Bash or a terminal and run:

```bash
ls ~/.ssh
```

* If you see files like `id_rsa` / `id_ed25519` → you already have an SSH key.
* If you only see `known_hosts` (like in your case) → you need to generate a new SSH key.

---

## **Step 2: Generate a new SSH key**

Run:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

* Replace `"your_email@example.com"` with your GitHub email.
* Press **Enter** to accept the default file location (`/c/Users/YourUser/.ssh/id_ed25519`).
* Optionally, set a **passphrase** for extra security (or leave empty).

You should see:

```
Your identification has been saved in /c/Users/YourUser/.ssh/id_ed25519
Your public key has been saved in /c/Users/YourUser/.ssh/id_ed25519.pub
```

---

## **Step 3: Copy your public key**

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy **all the text** (starts with `ssh-ed25519`).

---

## **Step 4: Add SSH key to GitHub**

1. Go to [GitHub → Settings → SSH and GPG keys](https://github.com/settings/keys)
2. Click **New SSH key**
3. Give it a **Title** (e.g., “My Laptop”)
4. Paste your **public key** into the “Key” field
5. Click **Add SSH key**

---

## **Step 5: Test your SSH connection**

Run:

```bash
ssh -T git@github.com
```

Expected output:

```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

✅ This confirms that your SSH key is working correctly.

---

## **Step 6: Update your Git repository to use SSH**

Check the current remote URL:

```bash
git remote -v
```

* If it shows HTTPS (like `https://github.com/username/repo.git`), switch to SSH:

```bash
git remote set-url origin git@github.com:username/repo.git
```

---

## **Step 7: Clone, push, and pull using SSH**

Now you can safely run:

```bash
git clone git@github.com:username/repo.git
git add .
git commit -m "My changes"
git push origin main
```

No password prompt will appear; authentication uses your SSH key.

---

