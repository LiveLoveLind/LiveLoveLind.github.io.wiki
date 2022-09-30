##  Resources for both just added & added several commits ago

**If you commit a file over 100 MB **

https://medium.com/analytics-vidhya/tutorial-removing-large-files-from-git-78dbf4cf83a 

**What Not to Do**
Often a beginner’s first intuition is just to make a new commit that deletes the large file, something like:

`git rm csv_building_damage_assessment.csv`
`git commit -m "removing large file"`

## Resources on last commit removal
https://gist.github.com/CrookedNumber/8964442

Removing the last commit

To remove the last commit from git, you can simply run `git reset --hard HEAD^` If you are removing multiple commits from the top, you can run `git reset --hard HEAD~2` to remove the last two commits. You can increase the number to remove even more commits.

If you want to "uncommit" the commits, but keep the changes around for reworking, remove the "--hard": `git reset HEAD^` which will evict the commits from the branch and from the index, but leave the working tree around.

If you want to save the commits on a new branch name, then run git branch newbranchname before doing the git reset.

Use these 2 following commands:

`git reset --hard HEAD^`
`git push origin -f`