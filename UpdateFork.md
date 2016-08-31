# How do I update my fork?

Sometimes after creating a [[pull request (PR) | Glossary#pull-request]], other
PRs are merged, causing a conflict with your own. One of the steps for
[[resolving this conflict | UpdatePullRequest]] is to update your [[fork |
Glossary#fork]] with the latest changes from [[upstream | Glossary#upstream]].

1.   Navigate to the parent gitHub repository (in WDI this will belong to ga-wdi-boston). Grab the SSH link. ![SSH link](http://i.imgur.com/eAUKKsQ.png).
2.   Open terminal, and navigate to the correct directory (in this example we're using the `jquery-ajax-delete` repo).
3.   Type the command `git remote add upstream git@github.com:ga-wdi-boston/<insert repo name here>`. (again, here we're using `git remote add upstream git@github.com:ga-wdi-boston/jquery-ajax-delete.git`).
4.   `git remote -v` will confirm you've added the correct upstream repo.
5.   Run the command `git fetch upstream`.
6.   Run the `git pull upstream master` to pull and rebase the upstream master branch
7.   IF you get merge conflicts, seek help from a consultant. If this is `6.` was successful, all you need to do is update your origin by typing `git push origin`
8.   **DANGER ZONE!! For consultants ONLY!!! Do not go passed this point if you do not know what you're doing!!!**
9.   Run `git rebase --abort` then `git log`. 
10.  Find the last commit that diverges from upstream (the last one that was pushed and merged into master on gitHub), and copy that commit SHA. 
11.  If you want to save your current commits that ARE out of sync you can run `git checkout -b <new-branch-name>` and those commits will be saved there (yes, we're about to blow away commits on `master`).
12.  Run `git checkout master` then `git reset --hard <your-shiny-new-commit-SHA>`
13.  `git fetch --all`
14.  `git pull upstream master`
15.  `git push origin` 
16.  Solution branch too? `git pull upstream solution` and `git push origin solution`

Remember! `git log` is your friend!