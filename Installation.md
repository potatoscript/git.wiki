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




