- To view what we have changed in a given commit that is when we use the show command<br>
  There are two ways to reference the commit <br>
  (1) Reference it using its unique identifier - we don't have to type all the seven characters we can type fewer characters<br>
      as long as we don't have another commit whose id starts with these characters<br>
      `$ git show d60`<br>
  (2) Another way is to use the head pointer - If HEAD is currently in front of last commit so to view the last commit<br>
      we can type a tilde and  then specify how many steps we want
      `$ git show HEAD~1`

- To see the final version the exact version that is stored in this commit<br>
  To bring down the last command git show head tilde one then we type a colon and specify the full path to a file <br>
  `$ git show HEAD~0:.gitignore`

- To see all the files and directories in a commit<br>
  `$ git ls-tree` tree is a data structure for representing hierarchical information - we can have nodes and these nodes can have children<br>
  `ls-tree` means list all the files in a tree <br>
  `$ git ls-tree HEAD~1` - file will be represented by `blob` and directory will be represented by `tree` <br>
  




