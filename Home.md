# Git workflow & styleguide

## Git workflow
###Make a fork
	Create a fork from the main repo to your github profile.
	Clone the repo to your machine from your fork. 
	Do not clone from the main repo.

###Add a remote 
	After pulling down the repo, add a remote:
	git remote add upstream [git url of the master repo] 

###Make your own branch
	git checkout -b [name of your branch]

###Commit and rebase
	git pull --rebase upstream development

