## Config
- git config --global user.name ""
	- Sets global username
- git config --global user.email "" 
	- Sets global email
- git config
	- Prints config help files
- git help \<command>
	- List options for running command
## Basic
- git branch -f
    - Force branch movement
- git merge
    - Create merge with two parents
- git rebase
    - Move commit chains to create single history 
- git cherry-pick
    - Move single commits to other locations
- [source]:[destination]
    - Specify source and destination after fetch, push or pull
## Movement
- ^ 
    - Moves one commit back
- ~[number]
    - Moves a number of commits back
- ^[path]
    - Chooses which path to take back through history
## General
- git init
	- Initialize repository
- git clone [name] [url] [dir]
	- Clones remote repository with name into dir
- git remote add origin [url]
	- Connect local and remote repository
- git status 
	- Print current staging for branch
- git log
	- Print all commits
	- --oneline
		+ prints log in one line
    - -S"[string]"
        - Searches git history for commits containing file name
- git add
	- Add files to staging area
	- -all / .
		+ Add all files in directory to staging
	- -p
		+ View all different changes in commits
- git rm --cached [filename]
	- Remove file from staging
- git commit
    - -m ""
        - Commit files in staging area with message
    - --amend --no-edit
        - Add small change to last commit
- git push -u origin master
	- Push code from local to remote
- git pull -u origin master
	- Pull code to local from remote
- git remote
	- -v
		+ List all remotes
	- Lists remotes
	- rename [old] [new]
		+ Renames branch from old to new
- git branch
	- Create or view branches
- git checkout
	- Change commits or branches
- git reset [hash]
	- Reset to previous commit
- git diff
	- Shows differences between current and commit
## Filter-Repo (change commit history)
- Create mailmap file
```
New Name <new@email.com> <old@email.com>
```
- git filter-repo --use-mailmap











