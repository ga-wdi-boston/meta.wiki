How do I submit assessments?
============================

Before working on the assessment...
-----------------------------------

1. Change into your WDI directory.
1. [[Fork and clone | ForkAndClone]] the assessment repository.
1. Change into the new directory.
1. Create and checkout a branch named `response`.
    ```
    git branch response
    git checkout response

    # OR

    git checkout -b response
    ```

While working on the assessment...
----------------------------------

1. Follow any further instructions in the assessment README.
1. Make [[small, cohesive commits | GoodCommit]] with a [[good commit message | GoodCommitMessage]].

After working on the assessment, before time runs out...
--------------------------------------------------------

1. Push your changes to your fork.
    ```
    git push -u origin
    ```
1. [[Issue a pull request | PullRequest]] from your `response` branch to the upstream `master` branch.