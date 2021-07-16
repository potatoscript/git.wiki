1. Installing GIT go to `http://git-scm.com/`

2. First Time Setup:
   - check version : <br>
     `$ git --version`
   - register your user-name and user-email<br>
     `$ git config --global user.name "Bruce"`<br>
     `$ git config --global user.email "Bruce@yahoo.com"`<br>
   - to check the value of the config : <br>
     `$ git config --list`
   - to clear the terminal just press `Ctrl + L`

2. Need Help
   - git help `<verb>`<br>
     `$ git help config`
   - git `<verb>` --help
     `$ git config --help` 

3. Getting Started
   - Two scenerios <br>
     (1) you got your own project in localhost and you want to tracking using git<br>
         - use `$ ls` to list out the project folder that you want to track on<br>
         - next `cd` to the folder <br>
         - to list all the file in the folder<br>
           `$ ls -la` <br>
         - after you decided the location of the project use `init` to create a git folder in your project <br>
           `$ git init` <br>
         - to remove the folder for tracking on the project use <br> 
           `$ rm -rf .git`
         - before commit we need to decide which file to be send to the repositories and which wont<br>
           let create a gitignore file via<br>
           `$ touch .gitignore `<br>
         - Add the file or folder that do not wish to be send to the repositories in the .gitignore file<br>
           `*.pyc` this will ignore all the .pyc extension file<br>
         - There are three area<br>
           a. Working Directory - Stage Fixes<br>
           b. Staging Area - Commit <br> 
           c. .git directory (Repository) - Checkout the project
         - To add your file to the Staging Area use `add` <br>
           a. use `$ git add <file>` to add individual file one by one<br>       
           b. use `$ git add -A` to add all the file at one time<br>
         - To remove the file from the Staging Area use `reset`<br>
           a. use `$ git reset <file>` to reset the particular file<br>
           b. use `$ git reset` to reset all files from the Staging Area<br> 
         - Next Commit to .git directory<br>
           a. `$ git commit -m "some message here"`<br>
           b. you can use `$ git log` to see the commit summary information<br>
         - you can use `$ git diff` to see the change on the code you had done

     (2) Cloning a REMOTE REPO - after commit you need to push to the remote area for sharing to other<br>
         - `$ git clone <url> <where to clone>`<br>
         - example : `$ git clone ../my_repo.git .` from my localhost or<br>
                     `$ git clone https://github.com/potatoscript/my_repo.git .` from web<br>
           Note the `.` at the end mean clone all the files and folder<br>
         - Pushing changes <br>
           we pull `$ git pull origin master` to get the latest changed repo then `$ git push origin master`







