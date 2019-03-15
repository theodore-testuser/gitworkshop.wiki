Hello colleagues,

This is a command recap for Workshop 1 (March 15, 2019). Don't be afraid to hit up the Git Support Group on teams if you have any questions.

We learned how to clone a repo: `git clone REPOADDRESS`

We learned about two important debugging commands: `git log` and `git status`

How to view all branches and which branch we are on: `git branch`

How to create branches: `git branch BRANCHNAME`

How to move between branches: `git checkout BRANCHNAME`

How to mark files for a commit: `git add .` or `git add FILENAME`

How to actually make a commit: `git commit -m "COMMIT MESSAGE"`

How to push our branch to the github repo: `git push` or `git push -u origin BRANCHNAME` if it is the first time

When you `git fetch`, Git gathers any commits from the target branch that do not exist in your current branch and stores them in your local repository. However, it does not merge them with your current branch. This is particularly useful if you need to keep your repository up to date, but are working on something that might break if you update your files. 

So, if you are trying to do a `rebase`, you want to `git checkout master`, `git fetch`, `git checkout BRANCHNAME`, `git rebase master` (make sure you are doing it from your branch), and finally do a `git push` from your branch and then open a pull request.

If you accidentally started working in your master branch or introduced changes you didn't want to there you do a: `git fetch origin` and then `git reset --hard origin/master` (all from your master branch). This will reset everything to how it is on the github master branch.

**HOT TIP**

A common mistake is to start creating code on your local master and realize later you are not in a branch.

**If you have not committed:** `git branch BRANCHNAME` and `git checkout BRANCHNAME` will let you continue working on the changed code and it will be as if it was in that branch from the start when you first commit.

**If you have already committed:** This is just as easy to fix without reseting the master branch. `git branch BRANCHNAME <sha1-of-commit>` and then `git checkout BRANCHNAME` **OR** `git branch BRANCHNAME HEAD~X` where X is the number of commits you want to go back (HEAD does not need to be replaced, it is literal) and then `git checkout BRANCHNAME`