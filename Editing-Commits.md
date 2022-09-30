##  Resources for both just added & added several commits ago

**If you commit a file over 100 MB**

https://medium.com/analytics-vidhya/tutorial-removing-large-files-from-git-78dbf4cf83a 

**What Not to Do**
Often a beginner’s first intuition is just to make a new commit that deletes the large file, something like:

`git rm csv_building_damage_assessment.csv`

`git commit -m "removing large file"`

**What to Do**
We need to amend (i.e. edit) the commit where the large file was added in order to “rewrite history”.

The number of commands required to do this depends on which commit added the large file. The two scenarios are:

1. The large file was just added in the most recent commit
2. The large file was committed prior to the most recent commit

see link for how to proceed

## Resources on last commit removal
https://gist.github.com/CrookedNumber/8964442

Removing the last commit

To remove the last commit from git, you can simply run `git reset --hard HEAD^` If you are removing multiple commits from the top, you can run `git reset --hard HEAD~2` to remove the last two commits. You can increase the number to remove even more commits.

If you want to "uncommit" the commits, but keep the changes around for reworking, remove the "--hard": `git reset HEAD^` which will evict the commits from the branch and from the index, but leave the working tree around.

If you want to save the commits on a new branch name, then run git branch newbranchname before doing the git reset.

Use these 2 following commands:

`git reset --hard HEAD^`
`git push origin -f`

##  Network too slow or Reboot Need or File size too large for Network connection 

![image](https://user-images.githubusercontent.com/89435521/193349694-f231fc45-addb-4ff9-8992-bd624a388aac.png)

Suggestions from the internet did not work, may have worked if it was a buffer issue (file size) 

But if not, checking the internet connection strength and finally a reboot may be all you need. 

![image](https://user-images.githubusercontent.com/89435521/193349835-6cf5b222-3e22-4e9a-819b-d442a22193cc.png)
