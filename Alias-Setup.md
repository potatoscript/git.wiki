# 🛠️ **ALIAS SETUP – Master Git with Shortcuts** 🚀  

Git commands can sometimes be **long and repetitive** 😩. Wouldn’t it be great if you could use **shortcuts** instead? 🎮  

**Git Aliases** allow you to create **custom shortcuts** to simplify frequently used commands. It’s like having a **magic wand** ✨ that reduces long commands to just a few keystrokes!  

In this guide, you’ll learn how to:  

✅ Set up aliases for commonly used Git commands  
✅ Save time by avoiding typing long commands  
✅ Manage and modify your aliases with ease  

---

# 📌 **What is a Git Alias?**  

A **Git alias** is a **shortcut** that maps a longer Git command to a shorter, more memorable name.  

✅ Instead of typing this:  
```sh
git commit -m "Initial commit"
```
✅ You can just type:  
```sh
git cm "Initial commit"
```

---

# 📌 **Step 1: Set Up Git Aliases**  

To create an alias, use this command:  
```sh
git config --global alias.shortcut 'command'
```

### ✅ **Example:**  
To create an alias for `git status`:  
```sh
git config --global alias.st 'status'
```
Now you can type:  
```sh
git st
```
Instead of:  
```sh
git status
```
🎉 **Success! Your first alias is ready!**  

---

# 📌 **Step 2: View All Existing Aliases**  

To see all the aliases you’ve set up:  
```sh
git config --get-regexp alias
```
✅ Output:  
```
alias.st status
alias.cm commit -m
alias.br branch
alias.co checkout
```
🎉 **This shows all your current aliases.**  

---

# 📌 **Step 3: Create Useful Git Aliases**  

Here are some of the most **useful Git aliases** to speed up your workflow:  

---

### 🎯 **Common Aliases**  

| **Alias**  | **Command**                        | **Description**                  |
|------------|------------------------------------|----------------------------------|
| `st`       | `status`                           | Check the status of your repo    |
| `ci`       | `commit`                           | Commit changes                   |
| `cm`       | `commit -m`                        | Commit with a message            |
| `co`       | `checkout`                         | Switch between branches          |
| `br`       | `branch`                           | Manage branches                  |
| `lg`       | `log --oneline --graph --decorate` | View clean, colored log history  |
| `df`       | `diff`                             | Show file differences            |
| `pu`       | `push`                             | Push changes to remote           |
| `pl`       | `pull`                             | Pull changes from remote         |
| `m`        | `merge`                            | Merge branches                   |

---

### 🟢 **Set Up These Aliases**  

To create these aliases, run the following commands:  

```sh
git config --global alias.st 'status'
git config --global alias.ci 'commit'
git config --global alias.cm 'commit -m'
git config --global alias.co 'checkout'
git config --global alias.br 'branch'
git config --global alias.lg 'log --oneline --graph --decorate'
git config --global alias.df 'diff'
git config --global alias.pu 'push'
git config --global alias.pl 'pull'
git config --global alias.m 'merge'
```
🎉 **Now your Git commands are shorter and faster!**  

---

# 📌 **Step 4: Create Advanced Git Aliases**  

You can also create **aliases with multiple commands** or **complex options**.  

---

### 🔥 **Alias to Add and Commit in One Command**  
```sh
git config --global alias.ac '!git add . && git commit -m'
```
Now you can use:  
```sh
git ac "My commit message"
```

---

### 🔥 **Alias to Push and Set Upstream Automatically**  
```sh
git config --global alias.puom '!git push -u origin $(git rev-parse --abbrev-ref HEAD)'
```
Now you can push to a new branch without specifying `-u origin branch-name` every time:  
```sh
git puom
```

---

### 🔥 **Alias to See Last Commit Details**  
```sh
git config --global alias.last 'log -1 HEAD'
```
Now you can see the **last commit** details with:  
```sh
git last
```

---

### 🔥 **Alias to Reset Last Commit**  
```sh
git config --global alias.undo 'reset --soft HEAD~1'
```
Now to **undo the last commit**:  
```sh
git undo
```

---

# 📌 **Step 5: Edit or Delete Git Aliases**  

If you need to **edit or delete** an alias:  

---

### 🟢 **Edit an Alias**  
To edit the Git configuration file:  
```sh
git config --global --edit
```
✅ This opens the config file where you can manually modify or add aliases.  

---

### 🟢 **Delete an Alias**  
To delete a specific alias:  
```sh
git config --global --unset alias.shortcut
```
✅ Example:  
```sh
git config --global --unset alias.cm
```
This removes the `cm` alias.  

---

# 📌 **Step 6: Verify Your Aliases**  

To check if your alias works:  
```sh
git alias-name
```
✅ Example:  
```sh
git st
```
🎉 **If it works, your alias is correctly configured!**  

---

# 📌 **Step 7: Save Aliases in `.gitconfig` File**  

All aliases are stored in the `~/.gitconfig` file. You can edit this file manually for faster management.  

### ✅ **Open .gitconfig File**  
```sh
nano ~/.gitconfig
```

### ✅ **Example Configuration**  
```
[alias]
    st = status
    ci = commit
    cm = commit -m
    co = checkout
    br = branch
    lg = log --oneline --graph --decorate
    df = diff
    pu = push
    pl = pull
    m  = merge
```
Save and exit the file to apply changes. 🎉  

---

# 📌 **Step 8: Bonus – Create Global Aliases**  

To create **global aliases** that work in any directory:  

```sh
git config --global alias.gl "log --oneline --graph --decorate"
```
✅ You can use this alias anywhere on your system.  

---

# 📌 **Step 9: View Git Aliases with Fancy Formatting**  

To see all aliases with **pretty formatting**:  
```sh
git config --get-regexp alias
```
Or to list all Git settings:  
```sh
git config --list
```




---

- alias is — it means a false name or nickname. So using git alias, we can assign a nickname to a long git command. <br>
  `$ git config --global alias.st status `<br>
`$ git config --global alias.alog log --oneline --decorate --graph --all`
