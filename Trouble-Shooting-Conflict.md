A. Merge conflicts
1. Local and Remote repo conflicts <br>
   `$ git stash` this going to get all the changing into our local directory and stash for a minute<br>
   we pull the content from the remote to local directory<br>
    `$ git pull origin master` <br>
   bring back our stash <br>
    `$ git stash list` list out all the stash <br>
    `$ git stash apply stash@{0}`  apply stash using the id in the list<br>
    `$ vim file1.txt` to remove the unwanted code <br>
    `$ git add .` add to staging <br>
    `$ git commit -m "some comment"` <br>
    `$ git push origin master` finally push to the remote <br>

2. Local and Local repo conflicts<br>
   - create conflict edit file1.txt in new branch and add commit to the branch and checkout to master branch<br>
   - modify the file1.txt in the master branch and merge  `$ git merge newbranch`<br>
   -  
   






