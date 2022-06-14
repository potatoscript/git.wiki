- 2022-06-15  
 1. Clone the project code from the gitHub or Bitbucket
 2. Create a branch in the Bitbucket at the feature branch or working branch
 3. In the local repository type `git fetch --all`  
 4. checkout the remote branch into your local repository `git checkout feature/branchName`
 5. after finish stash and commit push your updated branch into remote `git push origin feature/branchName`
 6. Next time if you want to get the latest updated branch `git pull origin`
 7. use `git merge --abort` to clear the unresolved conflict during merge
 8. to delete a branch `git branch -D branchName`
 9. to show the git commit files `git show commit_id --name-only`

- 2000
1. Create a branch using `$ git branch puzzle-game`
2. list your branch with `$ git branch`
3. use `$ git checkout puzzle-game` to workout with your branch
4. update your project and commit it using `$ git add -A` and then `$ git commit -m "some comment here"`
5. After commit push your branch to the origin `$ git push -u origin puzzle-game `
6. then you can check with `$ git branch -a`
7. Next merge the branch <br>
   (1) checkout to the main branch `$ git checkout main` <br>
   (2) pull out all the changer in the main while we working on our feature `$ git pull origin main`<br>
   (3) `$ git branch --merged` then `$ git merge puzzle-game`<br>
   (4) next push the main into the remote repository `$ git push origin main`
8. Delete the branch after push the update to the remote repository<br>
   (1) `$ git branch --merged` to check whether everything was successfully merged<br>
   (2) `$ git branch -d puzzle-game` delete the branch<br>
   (3) `$ git branch -a` to list the branch for checking<br>
   (4) `$ git push origin --delete puzzle-game` finally we also need to remove the branch from the local repository

   


