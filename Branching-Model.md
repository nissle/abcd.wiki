
This wiki page describes the branching model used for the documentation, diagrams and software. It also discusses how branches should be named. 

The branching model here is a simplified version of this successful branching model:
http://nvie.com/posts/a-successful-git-branching-model/

## master                                                                                                                

The master branch is the main branch of the repository and is where all feature and bugfix branches will branch from. When creating a new branch to start working on something perform the following commands:

First you'll want to make sure that you are on the master branch with:
```
$ git checkout master
```

Then you can checkout a new branch with:
```
$ git checkout -b feature-1-add-new-feature
```

In this example, `feature-1-add-new-feature` is a made up branch name to demonstrate the step. You will replace that with the name of your new branch. 

Rules about the `master` branch:
1. Do **not** push changes to master.
2. **Especially DO NOT force push changes to master** This will remove all of your peers work or could seriously damage the repository. 
3. All changes to master must come from **pull requests**. No direct changes (no matter how trivial).
4. The master branch MUST ALWAYS BUILD. If it doesn't at any point, then it will block everyone else from doing any work. 

For these reasons, always ensure that you are not on the `master` branch when you do a `git push`. Please remember that this can permanently damage the entire project if you are not careful.

## feature Branches

A `feature`-type branch is where you'll do your work for `feature` and `task`-type issues. If the issue you are working on is either of those, then checkout a branch with the following:

First ensure that you are on the master branch and that you have pulled the most recent changes:
```
$ git checkout master
```

Once on master, do a `git pull`:
```
$ git pull
```

Now it is ok to checkout a new branch with:
```
$ git checkout -b feature-1-add-new-feature
```

The branch name for a new feature branch contains the following:
1. Prefixed with the word `feature`
2. The issue number from GitHub
3. A small summary of the branch (usually the name of the issue minus punctuation/special characters)

Each of these parts are separated by dashes. Part 3 separates each word with dashes like so: 

```
feature-10-my-new-feature
```

## bugfix Branches

A `bugfix`-type branch is used for `bug`-type issues. If the change that the branch will be effecting is to resolve a bug, then use this branch type instead of a feature branch. 

First ensure that you are on the master branch and that you have pulled the most recent changes:
```
$ git checkout master
```

Once on master, do a `git pull`:
```
$ git pull
```

Now is it ok to checkout a new bugfix branch with:
```
git checkout -b bugfix-30-fix-screen-flicker-in-ui
```

Just like feature branches there are three parts to a bugfix branch:
1. Prefixed with the word `bugfix`
2. The issue number from GitHub
3. A small summary of the branch (usually the name of the issue minus punctuation/special characters)

Each of these parts are separated by dashes. Part 3 separates each word with dashes like so:

```
bugfix-30-fix-a-bug
```

## Pushing new branches to GitHub

When you are finished with your changes and have staged and commit everything, it is time to push. It should be reiterated that you **must make sure you are not on the master branch before pushing**.

The following command will push a new branch and its changes to GitHub:
```
$ git push -u origin feature-1-add-new-feature
```

The `-u` flag is short for `--set-upstream` which sets the server where you want the branch to be pushed to. 

Successive pushes can then be done with:
```
$ git push
```

WARNING: Do not use the `-f` or `--force` option when pushing. This will overwrite the history on the server. This is especially bad when you've already submit a pull request because things change while others are reviewing it.

## Making Pull Requests
                                                                                                                         
Once you've pushed your branch and are ready to have your work incorporated into the project, it's time to make a pull request. The destination branch of the pull request should be set to `master`. 

Things to remember:
1. Assign the pull request to the other team members (and no one else) so that we all have a chance to review the changes.
2. Set the milestone to whatever milestone that issue was a part of (if any).
3. Don't forget to fill in a subject line and description to explain your changes. Sometimes this is filled in for you, but feel free to add more. Any information that will help others in the group understand what you did is better.

Anyone marked as a reviewer can then leave comments and suggestions on the pull request. If they request that change needs to be made, you can checkout that branch and make further commits. Once you've addressed each comment with its own commit, you can then push those changes.

Once all comments have been addressed and the team agrees that the code can be merged, one of the approvers is free to click the merge button. 

## Deleting Branches After Merging

To help reduce the amount of clutter in our branching, if you merge a pull request, please also be sure to delete the source branch. 

## Merge Conflicts

If a change cannot be merged automatically, it may be necessary to resolve merge conflicts before merging can happen. An experienced member of the group should handle this as it is very easy to get confused or mess up as your doing it, resulting in bugs or breaking the build. 

For reference, the process for resolving a merge conflict is:

First checkout the destination branch (e.g. `master`)
```
$ git checkout master
```

Then do a `git pull`.
```
$ git pull origin master
```

Next, checkout the source branch (the branch associated with the pull request).
```
$ git checkout feature-1-add-new-feature
```

Once the source branch is checked out, run the following command:
```
$ git merge FETCH_HEAD
```

Resolve the merge conflicts with:
```
$ git mergetool
```

Once all of the conflicts have been resolved and committed, it is save to push the changes from the local source branch to the remote source branch:
```
$ git push
```

Finally, you can check the pull request in GitHub to make sure that there are no more conflicts and that the branch can be merged into the destination branch. 
                                                                                                                         
For more information on how to do this, please see: https://confluence.atlassian.com/bitbucket/resolve-merge-conflicts-704414003.html