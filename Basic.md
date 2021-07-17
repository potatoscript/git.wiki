- use `$ ls` to list out the project folder that you want to track on<br>
- next `cd` to the folder 

- create a directory for our project<br>
  `mkdir myproject` and then cd to the directory `cd myproject`

- after you decided the location of the project use `init` to create a git folder in your project <br>
  `$ git init`   to initializing empty Git repository in our project directory<br>
   NOTE: the .git file that create by init was hidden file and you should not do anything on it. <br>
         It will store all the history of our project .

- to list all the file in the folder<br>
  `$ ls`     for short list without hidden file<br>
  `$ ls -a`  for short list with hidden file<br>
  `$ ls -la` for full detail list with hidden file<br>

- to make your git command look beautiful you can download `posh-git` for window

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

- To View the status <br>
    a. `$ git status`    //for full status<br>
    b. `$ git status -s` //for short status

- To add your file to the Staging Area use `add` <br>
           a. `$ git add <file>` to add individual file one by one<br>       
           b. `$ git add -A` to add all the file at one time<br>
           c. `$ git add file.js file2.js` to staging multiple files<br>
           d. `$ git add .` to staging the current directory and all its content<br>
           e. `$ git add *.js` to staging with a pattern

- To remove the file from the Staging Area use `reset`<br>
           a. use `$ git reset <file>` to reset the particular file<br>
           b. use `$ git reset` to reset all files from the Staging Area<br> 

- Next Commit to .git directory<br>
           a. `$ git commit -m "some message here"`<br>
           b. you can use `$ git log` to see the commit summary information<br>

- you can use `$ git diff` to see the change on the code you had done






