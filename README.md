# Project generator shell scripts

Scripts that I use to generate project environments for various languages

### After running a script: git and GitHub (optional)

1. Install the github-cli package (the command varies by package manager)
2. `gh auth login`, then follow the prompts
3. `git add .`
4. `git commit -m "init"` (first commit of a new project)
5. `git remote add origin <url>.git`
6. `git push -u origin master` (yours might be "main", mine is "master")