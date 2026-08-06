# Learning Git

# Pre-info Learning Github

Git is useful for version control through cloud storage, it allows for past versions of code to be rolled back.

This can be useful as on a local system, code can be overwritten.

Collaborations can be held using Github because it allows for other users to download and modify the code and upload it back to the cloud.

Github allows for polyrepos to exist which can split a project into multiple folders to be individually changed.

Push - uploading to cloud
Stars - bookmarking
Fork - duplicating to your profile
Pull request - from another user who is wanting to push their modified version from fork

SSH keys - per device that tells the repository on cloud that you own it, useful for access permissions

```bash
git init 
git add .
git commit -m "message"
git remote -u add origin __

```

### basic teminal
cd - change directory
mkdir - make directory (folder)
touch - create
cd ../ - go back one level in the directory, repeat for more levels
open ./ start . - open the current directory in win explorer

ls - list every shown item in current directory
ls -la - list every item including hidden in current directory
ls -a - list every item including hidden in current directory (compact)

### git

#### working repository/ setup/ monitoring
git init to initialise on a local system
git clone 'link' to pull from the cloud (github)
git status is a summary of what files have been changed and the status of current staging


#### staging
To put into the staging area is to add
git must be notified of what changes are to be kept (staged)
git add --all
git add -A are the same and should be used for staging

items that are pulled from github are 'tracked'
new items made in the working directory are 'untracked'

git reset undos the last staging change
git add . can also be used but specifies the current directory and everything in it
git add * only stages new or modified files and not deleted ones (all visible not deleted)


#### commiting
git commit -m "" adds a message to the commit
git reset HEAD~ can reverse the last commit

#### deleting
if you want to delete a file and stage the changes then use
git rm '' to delete and stage change through terminal

a git reset only brings back the changes in stage not the actual files
git reset --hard brings back both the stage changes and the deleted files
to delete using git rm '' will require that '' is commited or truly unwanted

--force completely delets the file
--cached only removes it from staging (intact in working directory)

git rm -r <folder> is recursive and deletes all in the folder, without will leave the contents

#### logs 
git log - for long form
git log --oneline for compact

## branches

The main branch is for the main project
Adding another branch allows for a safe and organized form of testing
it is then merged to the main when the result is satisfactory

git branch is used to find all the branches that are listed
git branch '' adds '' as another branch (inherits the main branch)
it has the same content
* indicates the current branch

git checkout '' moves to that branch
changes made in the other branch stay in that branch even if you move back

### merge

git merge '' merges '' branch into the current one
use to update side branches and append additions to main

### checkout

checkout 'commit id from log' to move back to another commit
checkout main to return to the most recent commit

### diff

git diff 'id1' 'id2' will show the differences in the commits from the perspective of id1

### upload download

push - sending local changes to the remote 
git fetch - bringing remote to local without merging
git pull - bringing remote to local and merging

git push origin 'branch' will upload to remote, looking for the branch or creating a new one

### restore

git restore '' is used to revert changes to the last commit on local uncommited changes
. and full directories are viable here

git restore --staged ''

### stash

if working in a branch and have not commited changes yet, then switching to another branch will overwrite it.
using git stash will temporarily save those allowing you to not commit them just yet 

git stash pop will return the files saved 
git stash apply is used to return and keep the file from the stash
git stash list shows all remaining stash entries

### revert

git revert 'id' changes the current files to an older commit without deleting the commits inbetween
it creates a new commit of a past one

type :wq to write and quit

reset will return back to an older commit and discard the ones inbetween

### rebase

bringing full commits from other branches can be done using rebase
git rebase 'from this branch' whilst in the branch that the update should go to

this is cleaner than a merge, not recommended on shared projects







