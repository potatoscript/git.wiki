```git
echo "# puzzle_game" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main //rename the main branch of the project to main
git remote add origin https://github.com/potatoscript/puzzle_game.git
git commit -m 'commit message' //you need to make a first commit before you can push to origin(remote repository)
git push -u origin main
```
- to remove the remote
`git remote remove origin`