# 🛠 **GIT INSTALLATION – The Complete Beginner’s Guide** 🚀  

Welcome to **the first step** in learning Git! Before you start using Git, you need to **install it** on your computer. This guide will take you **step by step** through the installation process, whether you’re using **Windows, macOS, or Linux**.  

---

## 🔹 **What is Git?**  
Git is a **tool** that helps programmers **save** and **manage** their code. Think of it like a **magic notebook** 📓 that remembers **every change** you make to your code so you can **undo mistakes** and **work with others** easily.  

Before we start using Git, **we need to install it** on your computer! 🖥️  

---

# 📌 **Step 1: Check If Git is Already Installed**  

You might already have Git installed! Let's **check** first.  

### ✅ **Windows Users**  
1️⃣ Open the **Command Prompt**:  
   - Press **Windows + R**  
   - Type `cmd` and press **Enter**  

2️⃣ Type this command and press **Enter**:  
   ```sh
   git --version
   ```  

3️⃣ If Git is installed, you will see something like this:  
   ```
   git version 2.x.x
   ```
   🎉 **Git is already installed!** You can skip to Step 5.  

4️⃣ If you see **"Command not found"**, **Git is NOT installed**, so continue to **Step 2**.  

---

### ✅ **Mac Users**  
1️⃣ Open **Terminal**:  
   - Press **Command + Space**, type `Terminal`, and press **Enter**.  

2️⃣ Type this command:  
   ```sh
   git --version
   ```  

3️⃣ If Git is installed, you will see something like:  
   ```
   git version 2.x.x
   ```
   🎉 **Git is already installed!**  

4️⃣ If not, continue to **Step 2**.  

---

### ✅ **Linux Users**  
1️⃣ Open **Terminal** (Shortcut: `Ctrl + Alt + T`).  

2️⃣ Type:  
   ```sh
   git --version
   ```  
   - If Git is installed, it will show `git version x.x.x`  
   - If not, continue to **Step 2**.  

---

# 📌 **Step 2: Download Git**  

Now, let's **download Git** from the official website.  

🔹 **Go to this link**: [Git Official Website](https://git-scm.com/) 🌍  

💡 The website will automatically **detect** your operating system. Click the **Download** button for your system:  

✅ **Windows** – `Git for Windows.exe`  
✅ **Mac** – `Git for macOS.pkg`  
✅ **Linux** – See Step 3 for installation via Terminal  

---

# 📌 **Step 3: Install Git on Your Computer**  

## 🔹 **For Windows Users** 🖥️  

1️⃣ **Open the downloaded file** (`Git-2.x.x-64-bit.exe`).  
2️⃣ Click **Next** on the welcome screen.  
3️⃣ **Select Destination Folder** → Keep it as default and click **Next**.  
4️⃣ **Choose Components** → Keep everything **checked** and click **Next**.  
5️⃣ **Default Editor for Git** → Choose **Notepad++** or **VS Code** (recommended).  
6️⃣ **Adjust PATH Environment** → Choose **"Git from the command line and also from 3rd-party software"** (default).  
7️⃣ **HTTPS Library** → Select **"Use OpenSSL"** (default).  
8️⃣ **Line Endings** → Select **"Checkout Windows-style, commit Unix-style line endings"** (default).  
9️⃣ Click **Next** on all remaining screens and finally **Install**.  
🔟 After installation, click **Finish**. 🎉  

---

## 🔹 **For macOS Users** 🍏  

### 🟢 **Method 1: Using Xcode (Recommended)**
1️⃣ Open **Terminal** (`Command + Space`, then type `Terminal`).  
2️⃣ Type this command and press **Enter**:  
   ```sh
   xcode-select --install
   ```  
3️⃣ A pop-up will appear → Click **Install**.  
4️⃣ After installation, type:  
   ```sh
   git --version
   ```  
   🎉 **Git is now installed!**  

### 🟢 **Method 2: Using Homebrew**
1️⃣ Open **Terminal**.  
2️⃣ Install Homebrew (if you don’t have it):  
   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```  
3️⃣ Install Git:  
   ```sh
   brew install git
   ```  
4️⃣ Verify installation:  
   ```sh
   git --version
   ```  

---

## 🔹 **For Linux Users** 🐧  

### 🟢 **Debian/Ubuntu**  
```sh
sudo apt update  
sudo apt install git
```

### 🟢 **Fedora**  
```sh
sudo dnf install git
```

### 🟢 **Arch Linux**  
```sh
sudo pacman -S git
```

### 🟢 **Verify Installation**  
```sh
git --version
```
🎉 **Git is now installed!**  

---

# 📌 **Step 4: Configure Git (Very Important!)**  

Before using Git, we need to **set up your name and email**.  

🔹 **Open Command Prompt (Windows) or Terminal (Mac/Linux)**  
🔹 Type these commands, replacing `"Your Name"` and `"your.email@example.com"`:  

```sh
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

✅ **Check Configuration**  
```sh
git config --list
```
You should see your name and email saved! 🎉  

---

# 📌 **Step 5: Verify Git Installation**  

✅ Open **Command Prompt** or **Terminal**  
✅ Type:  
```sh
git --version
```
If you see something like `git version 2.x.x`, **Git is successfully installed!** 🎉  


---
1. Installing GIT go to `http://git-scm.com/`

2. First Time Setup:
   - check version : <br>
     `$ git --version`
   - register your user-name and user-email and default editor<br>
     `$ git config --global user.name "Bruce"`<br>
     `$ git config --global user.email "potatoscript@yahoo.com"`<br>
     `$ git config --global core.editor "code --wait"`  // the --wait is to let the terminal to wait for us to close the editor<br>
     `$ git config --global -e`  //this will open up the editor for your config setting<br>
   - to check the value of the config : <br>
     `$ git config --list`<br>
   - to config the end of line<br>
     `git config --global core.autocrlf true`  //window setting<br>
     `git config --global core.autocrilf input` // for LINUX or MAC

   - To use code editor to view the change diff:<br>
     (1) `$ git config --global diff.tool vscode` this just give a name for our diff tool that is vscode<br>
     (2) `$ git config --global difftool.vscode.cmd "code --wait --diff $LOCAL $REMOTE"` <br>
       this is to set how we going to launch the diff.tool. ($LOCAL and $REMOTE is the placeholders for the old and new copies of the file)<br>

   - to clear the terminal just press `Ctrl + L`

2. Connecting to GitHub with Secure Shell Protocol (SSH), which provides a secure channel over an unsecured network.<br>
   - Generating a new SSH key<br>
     `$ ssh-keygen -t RSA -C "potatoscript@yahoo.com"`<br>
   - Copy the SSH public key to your clipboard.<br>
     `$ clip < ~/.ssh/id_rsa.pub` <br>
   - Adding a new SSH key to your GitHub account: <br>
     `github profile -> setting -> SSH and GPG keys -> Paste your key into the "Key" field -> Click Add SSH key.`

3. Need Help
   - `$ git config -h` //for the short version of help<br>
   - git help `<verb>`<br>
     `$ git help config`
   - git `<verb>` --help
     `$ git config --help` 




