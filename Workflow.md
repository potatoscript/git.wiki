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

   


