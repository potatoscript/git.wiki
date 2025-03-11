# 🛠 **SETTING UP GIT – The Complete Beginner’s Guide** 🚀  

Now that you have **installed Git**, it’s time to **set it up** properly! Think of this as setting up your **gaming profile** before starting a new game. 🎮 You need to tell Git **who you are** and **how you want it to work** before you start using it.  

This guide will walk you through **everything** step by step. Even if you’ve never used Git before, **don’t worry!** By the end of this, your Git setup will be **perfect**! 🎯  

---

# 📌 **Step 1: Check If Git is Installed**  

Before setting up Git, let’s **confirm** that it’s installed properly.  

### ✅ **Windows Users**  
1️⃣ Open **Command Prompt** (Press `Windows + R`, type `cmd`, and hit **Enter**)  
2️⃣ Type this command and press **Enter**:  
   ```sh
   git --version
   ```  
3️⃣ If you see something like `git version 2.x.x`, **you’re good to go!** ✅  

If Git is **not installed**, go back to the **Installation** section and install Git first.  

---

### ✅ **Mac/Linux Users**  
1️⃣ Open **Terminal**  
2️⃣ Type:  
   ```sh
   git --version
   ```  
3️⃣ If you see a version number, **Git is installed!** 🎉  

---

# 📌 **Step 2: Set Your Name & Email in Git**  

Before using Git, you **must** tell it who you are. This is **very important** because Git records **who makes changes** to a project.  

### 🟢 **Set Your Name**  
Type the following command, replacing `"Your Name"` with **your actual name**:  
```sh
git config --global user.name "Your Name"
```
✅ Example:  
```sh
git config --global user.name "John Doe"
```

### 🟢 **Set Your Email**  
Type the following command, replacing `"your.email@example.com"` with **your real email**:  
```sh
git config --global user.email "your.email@example.com"
```
✅ Example:  
```sh
git config --global user.email "johndoe@example.com"
```

### 🟢 **Verify Your Settings**  
To check if Git saved your name and email, type:  
```sh
git config --list
```
You should see something like:  
```
user.name=John Doe
user.email=johndoe@example.com
```
🎉 **Congratulations! You’ve set up your identity in Git!**  

---

# 📌 **Step 3: Configure Default Branch Name**  

By default, Git used to name the first branch **“master”**, but now it recommends using **“main”**. Let’s make sure Git uses **“main”** as the default branch.  

Run this command:  
```sh
git config --global init.defaultBranch main
```
Now, every time you create a new Git project, it will **start with the “main” branch**. ✅  

---

# 📌 **Step 4: Enable Colored Output in Git** 🌈  

Git can show results in **color**, making it **easier to read**. Let’s turn it on!  

Run this command:  
```sh
git config --global color.ui auto
```
Now, Git will **automatically use colors** to highlight important information. 🎨  

---

# 📌 **Step 5: Set Up Git to Remember Your Password (Optional but Recommended)**  

If you plan to use Git with **GitHub, GitLab, or Bitbucket**, you’ll need to enter your username and password **every time** you push changes. 😩 Let’s **make Git remember it** so you don’t have to enter it each time!  

### ✅ **Windows Users**  
Run this command:  
```sh
git config --global credential.helper wincred
```

### ✅ **Mac Users**  
Run this command:  
```sh
git config --global credential.helper osxkeychain
```

### ✅ **Linux Users**  
Run this command:  
```sh
git config --global credential.helper cache
```
This makes Git **store** your credentials for **15 minutes**. If you want to store it longer (e.g., 1 hour), use:  
```sh
git config --global credential.helper 'cache --timeout=3600'
```
🎉 **Now, Git will remember your password!**  

---

# 📌 **Step 6: Configure Line Endings (Important for Windows Users)**  

Different operating systems handle **line endings** differently. If you're working on a team, this can cause **problems**. Git can **automatically fix** this for you!  

### ✅ **Windows Users**  
Run this command:  
```sh
git config --global core.autocrlf true
```
This makes sure Git **converts Windows-style line endings** to **Unix-style** when committing changes.  

### ✅ **Mac & Linux Users**  
Run this command:  
```sh
git config --global core.autocrlf input
```
This keeps **Unix-style line endings**, which is best for Mac/Linux.  

🎉 **Now, you won’t have line ending problems!**  

---

# 📌 **Step 7: Set a Default Text Editor for Git**  

When using Git, sometimes you’ll need to **write messages** (e.g., for commits). Git needs a **text editor** to open these messages.  

### ✅ **If you use VS Code (Recommended)**  
Run this command:  
```sh
git config --global core.editor "code --wait"
```
Now, Git will open **VS Code** when you need to write commit messages. 🎨  

### ✅ **If you use Notepad++**  
```sh
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

### ✅ **If you use Nano (Linux & Mac)**  
```sh
git config --global core.editor nano
```

Now, Git will always open your **favorite editor** when needed! 💻  

---

# 📌 **Step 8: Check Your Git Configuration**  

Once everything is set up, let’s **verify it**! Run this command:  
```sh
git config --list
```
You should see something like:  
```
user.name=John Doe
user.email=johndoe@example.com
core.editor=code --wait
color.ui=auto
init.defaultBranch=main
credential.helper=wincred
core.autocrlf=true
```
