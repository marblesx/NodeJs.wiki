# Use this workflow when using git #

## First - Create your keys

You will need to register your keys with stash, do this with the following command

        ssh-keygen -t rsa -C "your_email@example.com"

Copy the contents of your public key (~/.ssh/id_rsa.pub) and add it to the keys Stash has for your profile.

## Clone git repo

		git clone ssh://git@buchman.us.lmco.com:7999/gboe/genboe.git        

## Refresh git

The following command will refresh git's local knowledge of the branches available in origin.

        git checkout main
        git pull origin          

## Create branch - {dev|main|uat|hotfix|release} (active development) or Production (released code) ##

First, refresh your {dev|main|uat|hotfix|release}:

        git checkout {dev|main|uat|hotfix|release}
        git pull origin {dev|main|uat|hotfix|release}
        
Then, create your branch
        
        git checkout -b <branch-name>
        

## Checking Status of Branch

Getting the status of a branch will show you what files are modified, added, deleted, staged for commit or not staged for commit.

		git status
		

## Adding Files for commit

You should commit your changes locally when things are stable. In order to add files to commit you need to use either of these commands

		git add --all
		git add <file>
		
The git add will add all files or you can choose files to add.

## Removing Files for commit

You can remove files that show up in the status that you don't want there.

		git rm <file>
		
##Commiting Code

Once you added and removed all your files you can commit your code locally by running the following command.

		git commit -m"message here"

the ```-m``` mean message for the commit, entering ```git commit``` without the message will open your default editor.
	
## Squash commits prior to rebase or pull request ##

You should squash your commits prior to a rebase or pull request creation.  This is to minimize chances of merge issues and also minimize extraneous commits

To squash commits note the number of changes you've committed (for this example we'll assume you've performed 2 commits):

        git log
        git rebase -i HEAD~2
        
You'll now be launched into your preferred editor to decide how to handle the commits.  Change the first word/character of the second line (2nd line and all subsequent lines if squashing multiple commits) to 's' to squash this commit into the first.  Leave the first character of the first row as 'p' for 'pick' this commit to squash into.

## Rebase changes against a branch ##

You want to rebase your changes against {dev|main|uat|hotfix|release} prior to creating a pull request.  This ensures you have dealt with any merge conflicts present between your code and code in {dev|main|uat|hotfix|release}.  Always rebase against local {dev|main|uat|hotfix|release} by using the following workflow.

        git checkout {dev|main|uat|hotfix|release}
        git pull origin {dev|main|uat|hotfix|release}
        
You've now updated your local {dev|main|uat|hotfix|release} branch with the current codebase, time to rebase your changes.

        git checkout <your branch to rebase>
        git rebase -i {dev|main|uat|hotfix|release}
        
This will attempt to 'replay' your changes on top of the current {dev|main|uat|hotfix|release} branch, if there are any conflicts the rebase will stop and you can adjust files with conflicts in them (use `git status` to find these files).  Once conflicts are resolved `git add` these files back into your commit and use `git rebase --continue` to allow the rebase to continue.

Before you check in, it is good practice to run automated Unit tests to make sure your merge didn't affect the tests.

## Updating a Code Review branch ##

Once we push a code review branch we may need to update it based on reviews.
		
		git checkout cr-<branchname>
		...code...code...code..code..
		git add --all
		git commit -m"updating code"
		git rebase -i HEAD~2

We are doing the rebase here to squash our new commit to the other one, two messages should pop up. One message that lets us squash the commit and another one to update the new message

Depending if someone checked in code to (dev, main, hotfix, uat, release) we'll want to rebase back to dev
	
		git rebase -i (dev, main, hotfix, uat, release)
		...dealing with merges if any...
		git push origin cr-<branchname> -f

The ```-f``` command is needed because we are re-writing history on an origin branch.

		

## Create a pull request ##

Pull requests must start with `cr-` in order for stash to recognize them and fire a build through jenkins to run all unit tests and checkstyle rules.

        git checkout <your branch>
        git checkout -b cr-<yourbranch>
        git push origin cr-<yourbranch> [-f] (optionally need -f if you've rebased or squashed commits since you are rewriting git history)
        
Then go to stash and use the UI to create a pull request being sure to invite everyone for code review comments.  As you address comments you can choose to squash these commits, in which case you will perform a `git push origin cr-<your branch> -f` (the `-f` is for force push since you have rewritten history when you squash commits.  If you choose to not squash commits you should be able to simple use `git push origin cr-<your branch>`.  There is no requirement to squash commits once a pull request is open, it is a choice of the developer.  The commits SHOULD be squashed prior to opening a pull request but from that point on it's judgement based.
       
## Rename a branch ##

To rename a branch use
        
        git branch -m <new-name>
         
 
## Recovering a Deleted Local Branch ##

Theres a couple ways to recover a local branch. If you just deleted the wrong branch and want it back then the following commands will work

		git branch -D <branch_name>
		Deleted branch <branch_name> (was 130d7ba).    <-- This is the SHA1 we need to restore it!
		git checkout -b <branch_name> 130d7ba
		
Pretty simple. Now if you deleted a branch a couple hours ago, a couple days or even a week. Things get more complex. Hopefully you know the name of your deleted branch. Git holds logs located here ```<path to git project>\.git\logs``` Theres a file called HEAD, Opening HEAD up in notepadd++ will show a long log list. Locate the branch name. An example of the log file is below.

		f9701d62fbe64f2c8dae92f86bea6e5400bf3812 322a9ca1b612ad3fae8d2c6d25aa910a29609755 Kotwicki, Matthew <matthew.kotwicki@lmco.com> 1428502741 -0400	checkout: moving from dev to mk-travel_custom_fields
		
notice the commit ID's f9701d62fbe64f2c8dae92f86bea6e5400bf3812 is associated with dev while 322a9ca1b612ad3fae8d2c6d25aa910a29609755 is associated with mk-travel_custom_fields. We can create branchs off of these commit ID's 
		
 
## List Remote Branches ##

        git branch -r
        
## Track a Remote Branch Locally

        git checkout --track origin/<branchname>
		
## Set Configs

Sets the editor for git if you do a ```git commit``` with no -m"" for message it will open up VI to edit the message. You can use any editor you want. 

		git config --global core.editor "\"c:\Program Files (x86)\Notepad++\notepad++.exe\""
		
## Git Merge

Merging a file down the tree requires some leg work. It follows the same path as tfs though, get the change set merge it to dev, fix the conflicts and check it in.
Get the id of the commit that we want to merge down.
		git log -> get the id 
		
Get the branch we are merging too.

		git checkout <branch> 
		
make sure we have the most upto date code
		
		git pull origin <branch>
	
Create a new branch for merging

		git checkout -b <new branch name>

Get the commit we want to merge
		
		git cherry-pick ID
		
Once the merge is complete and conflicts are good. create the CR branch and push to origin.

		git checkout -b cr-<branchname>
		git push origin cr-<branchname>

merge - delete original branch

## Git Stash

Git stash is similar to a shelveset, while working you can temporary store changes and swtich branches without committing. Instead of working in git like this:

		 ... hack hack hack ...
		 git commit -a -m "WIP"
		 git checkout <branch>
		 edit emergency fix
		 git commit -a -m "Fix in a hurry"
		 git checkout my_wip
		 git reset --soft HEAD^
		 ... continue hacking ...

You can have a workflow like this.

		 ... hack hack hack ...
		 git stash
		 git checkout <branch>
		 edit emergency fix
		 git commit -a -m "Fix in a hurry"
		 git push <branch> etc..
		 git checkout my_wip
		 git stash pop
		 ... continue hacking ...
		 
To Find out how many stashs you have, you can show the list

		git stash list
		stash@{0}: WIP on dev: ad60e05 Merge pull request #11 in GBOE/genboe from cr-dev-merge to dev
		
```git stash``` will always place the stash on top of the queue

You can have multiple stash's, they will be indexed {0} , {1}..etc
Getting a stash that is not your most recent is easy. 

		git stash apply stash@{index}
		
Index is the stash number that we get from ```git stash list```
		
## Summary of a Checkin

A summary of GitWorkflow for checking in assume <branch> is the branch you are working out of(dev, main, hotfix, uat, release)

			git add –all (stage files modified files for commit) or
			git add <file>
			git commit (commit staged files on the branch)
			git checkout -b cr-<branch name>
			git rebase -i HEAD~2 (squash 2 committed branches down to one)
			git checkout <branch> (switch over to the dev, main, hotfix, uat, release branch)
			git pull origin <branch> (never run this command on your working branch)
			git checkout <my branch>
			git rebase –I <branch> (interactive rebase of my branch to the latest dev, main, hotfix, uat, release branch)
