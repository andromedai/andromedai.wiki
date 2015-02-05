git branches for WalnutiQ:
- `master` = only have releases that are working
- `develop` = most up to date with the most recent commits
  + `feature-issue_number `
     - creating a new feature branch = `git checkout -b feature-issue_number develop`
     - push the first time with -u = `git push -u origin feature-issue_number
     - implement your feature :) You will spend most of your time here...
     - make commits and push to your feature branch frequently
     - ending feature branch =
       + 1) `git pull origin develop` 
       + 2) `git checkout develop`
       + 3) `git merge --no-ff feature-issue_number` = --no-ff causes merge to always create a 
                                                                          new commit object so we don't lose the
                                                                          info that this once was a feature branch
       + 4) `git pull origin develop` = make sure you have the MOST recent version of develop branch
       + 5) `git push origin develop` = oh sh!t your code is on
                                                         https://github.com/quinnliu/WalnutiQ/tree/develop now
       + 6) `git checkout master`
       + 7) `git merge --no-ff develop`
       + 8) `git push origin master`
       + 9) `git branch -d feature-FEATURE_NAME` = delete branch feature-FEATURE_NAME
     