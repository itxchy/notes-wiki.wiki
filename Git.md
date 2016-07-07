# Git and GitHub

## [Pro Git book](https://git-scm.com/book/en/v2)  

* [Caching your Password in Git](https://help.github.com/articles/caching-your-github-password-in-git/)

## Git Commands
### diff  

`git diff`

This command will show the differences between the current files and previous commit.

### Branches

* https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches
* https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches  


##### List Branches

`$ git branch`

##### Create a New Branch

`$ git checkout -b [name_of_your_new_branch]`

##### Push a New Branch

`$ git push origin [name_of_your_new_branch]`

##### Add a New Remote for your Branch

`$ git remote add [name_of_your_new_branch] [remote_url] `

##### Push Changes from your Commit into your Branch

`$ git push origin [name_of_your_remote]`

##### Update your branch when the original branch from official repository has been updated

`$ git fetch [name_of_your_remote]`

##### Then you need to apply to merge changes, if your branch is derivated from develop you need to do

`$ git merge [name_of_your_remote]/develop`

##### Delete a branch on your local filesystem

`$ git branch -d [name_of_your_new_branch]`

##### To force the deletion of local branch on your filesystem

`$ git branch -D [name_of_your_new_branch]`

##### Delete the branch on github

`$ git push origin :[name_of_your_new_branch]`

### Merging

* https://git-scm.com/book/ch3-2.html

`$ git checkout -b iss53`

Switched to a new branch "iss53"
This is shorthand for:

`$ git branch iss53`  
`$ git checkout iss53`

`$ git checkout master`  
Switched to branch 'master'

`$ git checkout master`  
`$ git merge hotfix`  
Updating f42c576..3a0874c  
Fast-forward  
 index.html | 2 ++  
 1 file changed, 2 insertions(+)  