# 🛠️ **.bashrc FILE – Master Git with Custom Shortcuts** 🚀  

Want to make Git even **faster and easier**? 🎮 Say hello to the **`.bashrc` file**!  

The `.bashrc` file is your personal **command center** that lets you:  

✅ Create **persistent Git aliases** 🔥  
✅ Customize your **terminal environment** 🖥️  
✅ Automatically load your **favorite Git shortcuts** 🕹️  
✅ Save **time** by avoiding repetitive commands ⏳  

In this guide, we’ll:  

✅ Create a `.bashrc` file  
✅ Add useful Git aliases and shortcuts  
✅ Reload the `.bashrc` file and test your aliases  

---

# 📌 **What is a .bashrc File?**  

`.bashrc` is a **shell script** that runs whenever you open a new terminal window. It lives in your **home directory** and can be used to:  

🎯 **Set up custom aliases**  
🎯 **Add environment variables**  
🎯 **Change terminal behavior**  

By using `.bashrc`, you can create **persistent Git shortcuts** that stay active even after restarting your system.  

---

# 📌 **Step 1: Locate or Create Your .bashrc File**  

### 🟢 **Check if You Have a .bashrc File**  
Open a terminal and run:  
```sh
ls -a ~
```
✅ Look for `.bashrc` in the list.  

---

### 🟢 **If You Don’t Have It, Create It**  
To create a `.bashrc` file:  
```sh
touch ~/.bashrc
```
✅ This creates an empty `.bashrc` file in your home directory.  

---

# 📌 **Step 2: Open and Edit Your .bashrc File**  

### 🟢 **Open .bashrc File Using Nano**  
```sh
nano ~/.bashrc
```

---

### 🟢 **If You Prefer Using VS Code**  
```sh
code ~/.bashrc
```
✅ This opens the `.bashrc` file for editing.  

---

# 📌 **Step 3: Add Git Aliases in .bashrc**  

Aliases in `.bashrc` follow this format:  
```sh
alias shortcut='command'
```

---

### 🎯 **Add Basic Git Aliases**  

Add the following lines to your `.bashrc` file:  

```sh
# Git Shortcuts
alias gs='git status'
alias ga='git add'
alias gc='git commit -m'
alias gco='git checkout'
alias gb='git branch'
alias gd='git diff'
alias gl='git log --oneline --graph --decorate'
alias gp='git push'
alias gpl='git pull'
alias gm='git merge'
```

✅ **Explanation:**  

- `gs` → `git status`  
- `ga` → `git add`  
- `gc` → `git commit -m`  
- `gco` → `git checkout`  
- `gb` → `git branch`  
- `gd` → `git diff`  
- `gl` → `git log --oneline --graph --decorate`  
- `gp` → `git push`  
- `gpl` → `git pull`  
- `gm` → `git merge`  

---

### 🎯 **Add Advanced Git Aliases**  

To speed up your workflow, add these **advanced Git shortcuts**:  

```sh
# Advanced Git Shortcuts
alias gac='git add . && git commit -m'
alias grh='git reset --hard HEAD'
alias gpo='git push origin'
alias gcm='git commit -m'
alias gcl='git clone'
alias glast='git log -1 HEAD'
alias grv='git remote -v'
alias gundo='git reset --soft HEAD~1'
alias gsave='git stash'
alias gpop='git stash pop'
```

✅ **Explanation:**  

- `gac` → Add and commit changes in one step  
- `grh` → Reset last commit and discard changes  
- `gpo` → Push to origin  
- `gcm` → Commit with a message  
- `gcl` → Clone a repository  
- `glast` → Show details of the last commit  
- `grv` → View all remotes  
- `gundo` → Undo the last commit without losing changes  
- `gsave` → Stash current changes  
- `gpop` → Apply stashed changes  

---

# 📌 **Step 4: Add Custom Git Functions to .bashrc**  

You can also add **functions** to `.bashrc` to automate complex Git operations.  

---

### 🔥 **Add a Function to Delete Merged Branches**  
```sh
# Delete Merged Branches
delete-merged-branches() {
  git branch --merged | grep -v "\*" | xargs -n 1 git branch -d
}
```
✅ Usage:  
```sh
delete-merged-branches
```

---

### 🔥 **Add a Function to Show Last 5 Commits**  
```sh
# Show Last 5 Commits
last5() {
  git log -5 --oneline
}
```
✅ Usage:  
```sh
last5
```

---

### 🔥 **Add a Function to Switch to the Main Branch**  
```sh
# Switch to Main Branch
gomain() {
  git checkout main
}
```
✅ Usage:  
```sh
gomain
```

---

# 📌 **Step 5: Reload Your .bashrc File**  

After editing `.bashrc`, you need to **reload** it to apply the changes.  

```sh
source ~/.bashrc
```
✅ **Success!** All your Git aliases and functions are now active!  

---

# 📌 **Step 6: Test Your Git Aliases and Functions**  

Open a new terminal and try your new Git shortcuts.  

✅ **Examples:**  
```sh
gs      # Equivalent to git status
gac "Add all changes"  # Add and commit all changes
gl      # View clean commit history
gpo main   # Push changes to origin/main
delete-merged-branches  # Delete merged branches
```

---

# 📌 **Step 7: Backup Your .bashrc File**  

To ensure you don’t lose your custom configuration, back up your `.bashrc` file:  

```sh
cp ~/.bashrc ~/.bashrc.backup
```
✅ **Restore Backup**  
```sh
cp ~/.bashrc.backup ~/.bashrc
```

---

# 📌 **Step 8: Create a .bash_profile (Optional)**  

If `.bashrc` is not loaded automatically, add this line to your `.bash_profile` to load it:  
```sh
if [ -f ~/.bashrc ]; then
  . ~/.bashrc
fi
```
✅ Run:  
```sh
source ~/.bash_profile
```


---
1. Open Terminal and enter: to create the bashrc file
   ```
   touch ~/.bashrc
   ```
2. To edit the file use
   ```
    nano ~/.bashrc
   ```
  - note no space allowed
    ``` 
     alias status=`git status`
     alias commit=`git commit`
    ```
3. To quit and save type `Ctrl + x` and press `y`
4. To apply the change of .bashrc or to use it type 
   ```
     source ~/.bashrc
   ```






