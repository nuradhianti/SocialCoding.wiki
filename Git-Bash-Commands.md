`git status`<br />
check if git is initialized in current directory. list of all files to be committed

`git init`<br />
start a new repository in current directory

`git config ––global user.name “[name]”`<br />
`git config ––global user.email “[email]”`<br />
set author name, email to be used with commits

`git remote add [variable name] [Remote Server Link]`<br />
connect local repository to remote server (i.e. Github)

`git clone [url]`<br />
copy a repository from url in remote server to current directory in local system

`git commit -m “[Your commit message]”`<br />
record file in version history

`git commit -a`<br />
add all files in directory and commit

`git add [file]`<br />
add a file to the staging area

`git add .`<br />
add all files in current directory to staging area

`git push [variable name] master`<br />
`git push [variable name] [branch]`<br />
`git push -all [variable name]`<br />
send commits in local repository (either master branch, a branch, or all branches) to remote server

`git pull [Repository Link]`<br />
fetch and merge changes in remote server to local repository

`git log`<br />
list of version history in current branch

`git merge [branch name]`<br />
merge specified branch into the current branch

`git branch`<br />
list of all local branch in current repository

`git branch [branch name]`<br />
create a new branch

`git branch -d [branch name]`<br />
delete branch

`git diff`<br />
show file differences which are not yet staged

`git diff -staged`<br />
show differences between files in staging area and latest version

`git diff [first branch] [second branch]`<br />
show differences between two branches

`git checkout [branch name]`<br />
switch to branch