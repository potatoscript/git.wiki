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