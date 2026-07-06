## Branches
* Delete local: `git branch -d <branch_name>`
* Force delete local (if un-merged): `git branch -D <branch_name>`
* Merge: `git merge <branch> --no-commit`
* List remote branches: `git branch -r` ([see also](https://stackoverflow.com/questions/3471827/how-do-i-list-all-remote-branches-in-git-1-7))
* Checkout tracking branch with multiple remotes: `git checkout -t <name of remote>/test`

## Tags
* List: `git tag`
* Push: `git push origin <tag_name>`
* Remove untracked files: `git clean -f`
* List remote tags: `git ls-remote --tags origin` or `git ls-remote --tags`

## Submodules
A 'submodule' references a specific commit of some remote repository, the contents of that commit can be checked out as a subfolder of the containing repository. Additionally, a 'tracked' branch can be referenced, supporting an update mechanism to newer commits on that branch.


***
[Home](Home)