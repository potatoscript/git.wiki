- Once git tracks a file it stores every version of that file in its database<br>
  If you screw things we can always restore a file or a directory to a previous version<br>

- let delete a file and show how to restore it<br>
  `$ git rm file1.txt`<br>
   and next commit it
  `$ git commit -m "Delete file1.txt"`

- to restore back the file<br>
  (1) Undo or revert the last commit<br>
  (2) Restoring a file to a previous version<br>
      `$ git restore --source=HEAD~1 file1.txt`

By default the git will restore the file from the next environment or the next area so if the file you want to restore<br>
is in the working directory git will restore it from the staging area and if the file is in the staging area git will<br>
restore it from the last snapshot or the last commit.    