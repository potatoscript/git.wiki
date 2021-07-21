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

- to see the content of a file `$ cat file.txt`

- to make your git command look beautiful you can download `posh-git` for window

- to remove the folder for tracking on the project use <br> 
           `$ rm -rf .git`

- Ignoring Directory or File<br>
  Before commit we need to decide which file to be send to the repositories and which wont<br>
  a. Create a gitignore file via `$ touch .gitignore ` or <br>  
     `$ echo logs/ > .gitignore` this will create a .gitignore file with logs/ content<br>
      - use `code .gitignore` to open the .gitignore in our editor and add the directory and file to be ignored example: logs/ *.log<br>
  b. If you add and commit the directory before adding it to the .gitignore its wouldn't ignore it<br>
     - to solve this problem we need to remove this directory from the staging area<br>
     - let list out all the files in the staging area using `$ git ls-files`<br>
       `$ git rm --cached -r <files> or <directory>` this will only remove the directory or file from the staging are only not working dir<br>
     - let check at `https://github.com/github/gitignore` to check the gitignore file for difference programming language.<br>
  c. you can get the template of the .gitignore at<br> 
     https://www.codegrepper.com/code-examples/csharp/asp.net+core+.gitignore


- Add the file or folder that do not wish to be send to the repositories in the .gitignore file<br>
           `*.pyc` this will ignore all the .pyc extension file<br>

- Add file to the directory or project 
  1. `$ echo "some content here" > file1.txt` or
  2. `$ touch file1.txt` without adding any content to it

- To add more content to the file we use `>>` in the echo <br>
  `$ echo "new line of content" >>` file1.txt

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
   c. or use `$ rm <file>`  only remove from the origin not at staging area<br>       
   d. use `$ git rm <file>` can remove the file from the origin and staging area<br> 

- Next Commit to .git directory = Now we have a snapshot in the staging area ready to be permanently stored in our repository<br>
   a. `$ git commit -m "some message here"`<br>
   b. you can use `$ git log` to see the commit summary information<br>
   c. If short one-linear description is not sufficient<br> 
      you want to explain some details to give context for example if you worked on a bug<br>
      In situations like this we drop the message and just type `$ git commit` and press enter this opens our default editor.<br>
      A short description should be less than 80 characters then we add a line break<br>
      And follow by Long description<br>

- you can use `$ git diff` to see the change on the code you had done

- you can skip the staging step as well only if you know what you are doing if you are 100% sure that your code<br>
  your change don't need to be reviewed because that's the whole point of having a staging area<br>
  `$ git commit -a -m "message here"` you are skipping `$ git add -a` or<br>
  `$ git commit -am "message here"`
 
- move and rename the file<br>
  `$ mv file1.txt main.js` the file1.js was renamed to main.js<br>
  next we need to staging the change <br>
  `$ git add file1.txt` and `$ git add main.js`<br>
  - if we use `$ git mv file1.txt main.js` we don't need to run `$ git add file1.txt` and `$ git add main.js` again<br>



 




