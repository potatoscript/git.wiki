- to undo the add in the staging area<br>
  `$ git reset --hard or --soft` this is old version and very confusing so now changed to `restore` instead of `reset`<br>
  `$ git restore --staged file1.txt` we can also list multiple files here and also use patterns and restore everything <br>
   in the staging area simply use a period `.` <br>

- `restore` = git took the last copy of this file from the last snapshot and put it in the staging area

## Discarding Local Changes 
- To remove all these new untracked files we have to type `clean`<br>
  `$ git clean` it is a dangerous operation if you accidentally remove these files there is no way you can recover them<br>

- `$ git clean -fd` 