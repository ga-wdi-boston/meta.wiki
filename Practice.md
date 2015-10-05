How do I submit practice assignments?
=====================================

Before working on the assignment...
-----------------------------------

1. Change into your WDI directory.
1. [[Fork and clone | ForkAndClone]] the assignment repository.
1. Change into the new directory.
1. Create and checkout a branch. Name it whatever you like.
    ```
    git branch <some_name>
    git checkout <some_name>

    # OR

    git checkout -b <some_name>
    ```

While working on the assignment...
----------------------------------

1. Follow any further instructions in the assignment README.
1. Make [[small, cohesive commits | GoodCommit]] with a [[good commit message | GoodCommitMessage]].

After working on the assignment...
----------------------------------

1. Push your changes to your fork.
    ```
    git push -u origin
    ```
1. [[Issue a pull request | PullRequest]] from your branch to the upstream `master` branch.