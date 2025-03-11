### home
# GIT Cheat Sheets:
| Title    | Remark/code  |
| -------------| -----|
| [Installation](https://github.com/potatoscript/git/wiki/Installation) | Setup and Configuration GIT `config`|
| [Alias Setup](https://github.com/potatoscript/git/wiki/Alias-Setup)|shortcut for those long long commands|
| [Basic Operation](https://github.com/potatoscript/git/wiki/Basic)|`init` `status` `commit` `cat` list `ls` `echo` `touch` `rm` |
| [Create Repository](#Create-Repository)|https://stackoverflow.com/questions/20325089/hosting-a-git-server-on-localhost|
| [.bashrc file](https://github.com/potatoscript/git/wiki/bashrc)|Create .bashrc file to store your own alias|
| [.gitignore file](https://github.com/potatoscript/git/wiki/gitignore)|https://www.codegrepper.com/code-examples/csharp/aspnet+core+gitignore|
| [Editing File](https://github.com/potatoscript/git/wiki/Editing-File)| read file `cat` and edit file `vim` or `code`|
| [Move your project to Remote](https://github.com/potatoscript/git/wiki/Move-Project-to-Remote) | `remote` `push` |
| [Restoring a File to an Earlier Version](https://github.com/potatoscript/git/wiki/Restore-File-Version)|`restore` |
| [Trouble Shooting Conflict](https://github.com/potatoscript/git/wiki/Trouble-Shooting-Conflict)|`stash`|
| [Unstaging Files](https://github.com/potatoscript/git/wiki/Unstaging-Files)|`restore` `clean` |
| [Viewing Staged & Unstaged Changes](https://github.com/potatoscript/git/wiki/View-Unstaged)|`diff --staged` `difftool` |
| [Viewing the History](https://github.com/potatoscript/git/wiki/View-History)|`log` |
| [Viewing a Commit](https://github.com/potatoscript/git/wiki/View-Commit)|`show` `ls-tree`|
| [Workflow basic](https://github.com/potatoscript/git/wiki/Workflow)|Clone Pull Push from Remote and create branch `branch` `merge`|
| [Workflow with feature branch](https://github.com/potatoscript/git/wiki/Workflow-feature)|using `tag`|
| [Wiki Repository](https://github.com/potatoscript/git/wiki/Wiki-Repository)||
| [Clone Repository](https://github.com/potatoscript/git/wiki/Clone-Repository)|clone all your GitHub repositories and their corresponding wiki repositories at once|

---

# **Comprehensive Git Tutorial: A Professional Guide**

## **Introduction**
Git is a powerful distributed version control system used by developers worldwide to manage source code efficiently. This tutorial provides a detailed guide on using Git effectively, covering fundamental and advanced commands for everyday workflows.

---
## **1. Configuring Git**
Before using Git, configure your global settings:

```bash
# Set your username
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@example.com"

# Verify your configuration
git config --global --list
```

If you work in multiple repositories, you can set repository-specific configurations using:

```bash
git config user.name "Repo-Specific Name"
git config user.email "repo-specific.email@example.com"
```

---
## **2. Initializing a Repository**

To create a new Git repository, navigate to your project folder and initialize Git:

```bash
git init
```

To clone an existing repository from a remote source:

```bash
git clone <repository-url>
```

Example:
```bash
git clone https://github.com/example/repo.git
```

---
## **3. Working with Branches**
### **Creating and Switching Branches**
```bash
git branch <new-branch-name>
git checkout <new-branch-name>
```
Alternatively, use:
```bash
git checkout -b <new-branch-name>
```

### **Merging Branches**
```bash
git checkout main
git merge <branch-name>
```

### **Deleting a Branch**
```bash
git branch -d <branch-name>
```
For remote branches:
```bash
git push origin --delete <branch-name>
```

---
## **4. Tracking and Committing Changes**

### **Checking Status**
```bash
git status
```

### **Adding Changes**
```bash
git add <file-name>
```
To add all changes:
```bash
git add .
```

### **Committing Changes**
```bash
git commit -m "Your commit message"
```

---
## **5. Undoing Changes**

### **Unstaging a File**
```bash
git reset HEAD <file-name>
```

### **Reverting a Commit**
```bash
git revert <commit-hash>
```

### **Resetting a Branch**
```bash
git reset --hard <commit-hash>
```

---
## **6. Working with Remote Repositories**

### **Viewing Remote Repositories**
```bash
git remote -v
```

### **Adding a Remote Repository**
```bash
git remote add origin <repository-url>
```

### **Fetching Remote Changes**
```bash
git fetch origin
```

### **Pulling Changes from Remote**
```bash
git pull origin main
```

### **Pushing Changes to Remote**
```bash
git push origin <branch-name>
```

---
## **7. Rebasing and Amending Commits**

### **Interactive Rebase**
```bash
git rebase -i HEAD~3
```

### **Amending the Last Commit**
```bash
git commit --amend -m "Updated commit message"
```

---
## **8. Cleaning Up a Repository**

### **Removing Untracked Files**
```bash
git clean -f
```

### **Optimizing the Repository**
```bash
git gc --prune=now
```

---
## **9. Resolving Merge Conflicts**

1. Open conflicted files and manually resolve issues.
2. Add resolved files:
   ```bash
   git add <resolved-file>
   ```
3. Continue the merge:
   ```bash
   git commit
   ```

---
## **10. Best Practices for Git**
- Commit frequently with meaningful messages.
- Use branches for new features.
- Pull before pushing to prevent conflicts.
- Clean up old branches regularly.
- Review changes with `git diff` before committing.

---
## **Conclusion**
By mastering these Git commands and best practices, you can manage source code efficiently and collaborate effectively in any development environment. Happy coding!






---

- rename branch name
 `$ git branch -m OLD-BRANCH-NAME NEW-BRANCH-NAME`

- If the problem is "main and master are entirely different commit histories.", the following will work
```git
git checkout master   
git branch main master -f    
git checkout main  
git push origin main -f 
```
### Create Repository
- Create a local repository instead of using github for the master branch
```git
mkdir /c/git
mkdir /c/git/testrepo.git
cd /c/git/testrepo.git
git init --bare
```
[home](#home)

---

GitHub provides **unlimited public and private repositories**, but there are storage limits:  

### **🔹 Repository Storage Limits**
- **Free accounts**:  
  - **Soft limit**: 1 GB per repository (recommended)  
  - **Hard limit**: 100 GB per repository (enforced by GitHub)  
  - Exceeding 1 GB may cause a warning from GitHub.  
- **GitHub Pro / Team / Enterprise**: Higher limits, but still **100 GB per repo**.

---

### **🔹 File Size Limits**
- **Individual file limit**: 100 MB (Git won't allow `push` for files larger than this).
- **Git Large File Storage (LFS)**: Supports files **over 100 MB** but has limits:
  - Free users get **1 GB of LFS storage** and **1 GB of LFS bandwidth** per month.
  - Exceeding this requires a paid plan.

---

### **🔹 Actions & Packages**
- **GitHub Actions storage**:
  - Free tier: **500 MB**  
  - Pro & Team: **2 GB**  
  - Enterprise: **50 GB**  
- **GitHub Packages**:
  - Free tier: **500 MB**  
  - Pro & Team: **2 GB**  

---

### **💡 How to Check Your Repository Size**
Run this in your repo:
```bash
git count-objects -vH
```
To check on GitHub:
1. Go to your **repo** > **Insights** > **Repository Size**.

---

### **🔹 How to Reduce Repo Size**
- Use **`.gitignore`** to exclude unnecessary files.
- Remove large files with:
  ```bash
  git filter-branch --force --index-filter "git rm --cached --ignore-unmatch BIG_FILE" --prune-empty --tag-name-filter cat -- --all
  ```
- Use **Git LFS** for large assets (`git lfs install && git lfs track "*.zip"`).

---


