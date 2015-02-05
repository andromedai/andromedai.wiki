Git flow is a technique to work on a team of programmers with a branch for each issue so that there are less merge conflicts! Original paper on how to use Git Flow [here](http://nvie.com/posts/a-successful-git-branching-model/). Below we have a simplified version of how to use Git flow:

git branches for andromedai:
- `master` = only have releases that are working with all tests passing
- `develop` = most up to date with the most recent commits from each finished feature branch
  + `feature-issue_number `
     - creating a new feature branch = `git checkout -b feature-issue_number develop`
     - push the first time with -u = `git push -u origin feature-issue_number`
     - implement your feature :) You will spend most of your time here...
     - make commits and push to your feature branch frequently
     - type the following when you are done committing to your feature branch =
       + 1) `git pull origin develop` 
       + 2) `git checkout develop`
       + 3) `git merge --no-ff feature-issue_number` = --no-ff causes merge to always create a 
                                                       new commit object so we don't lose the
                                                       info that this once was a feature branch
       + 4) `git pull origin develop` = make sure you have the MOST recent version of develop branch
       + 5) `git push origin develop` = oh sh!t your code is on the [develop branch
            (https://github.com/andromedai/andromedai/tree/develop) now
       + 6) `git checkout master`
       + 7) `git merge --no-ff develop`
       + 8) `git push origin master`
       + 9) `git branch -d feature-FEATURE_NAME` = delete branch feature-FEATURE_NAME
     