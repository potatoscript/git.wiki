- `$ git diff --staged` to see what we have in the staging area that is going in the next commit<br>

- to see the diff in our working area that are not staged yet to do that we run git diff without any arguments<br>
  `$ git diff` it will be no output if you already staged all the changes in our working directory <br>
   we can see the unstage changes

- Visual Diff Tools : we can use the visual tool to see the content <br>
  a. we have to set two configuration settings<br>
     (1) `$ git config --global diff.tool vscode` this just give a name for our diff tool that is vscode<br>
     (2) `$ git config --global difftool.vscode.cmd "code --wait --diff $LOCAL $REMOTE"` <br>
       this is to set how we going to launch the diff.tool. ($LOCAL and $REMOTE is the placeholders for the old and new copies of the file)<br>
     
  b. let check the setting with `$ git config --global -e`



 



