# git checkout vs git switch
`git checkout` is older and does several jobs: switching branches, checking out a tag or commit, and restoring files. That versatility (유연성, 다재다능함) can make its intent less clear. \
`git switch` is newer and specifically for changing branches.

`git switch` is used for checking the code in that commit. If you switch branch HEAD is pointing the branch name but if you use --detach then the HEAD will point to the commit.

*Changing branch
> HEAD > master > commit

*Switching to tag using --detach
> HEAD > commit

`git switch` is normally used when you want to check the old code/commit. If you want to make changes use `git checkout`

# Git stash
git stash \
git stash pop \
git stash list \
git stash pop 1\
git stash pop 2