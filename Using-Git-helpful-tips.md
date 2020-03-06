# InventoryAPI Git Guide

#*WIP*
## When starting to work always:

- git fetch

- git rebase origin/master

- git pull --rebase    -> this does the same thing as git fetch && git rebase origin/master
------
## Before pushing commits to master branch do the following:

- **git add <file name>**

- **git commit**

- **git pull -rebase**

- fix any merge conflicts if they exist

- **git add <files with changes>** and then **git commit --amend** to apply changes to current commit.

- **git push**

------
## hiding/stashing away your changes

- git stash : to hide your current changes and set code to current local master

- git stash pop : to unhide your changes