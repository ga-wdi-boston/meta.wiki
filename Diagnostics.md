# How do I submit diagnostics?

## Before working on the diagnostic...

1.   Change into your WDI directory.
1.   [[Fork and clone | ForkAndClone]] the diagnostic repository.
1.   Change into the new directory.
1.   Create and checkout a branch named `response`.

    ```sh
    git branch response
    git checkout response

    # OR

    git checkout -b response
    ```

## While working on the diagnostic...

1.   Follow any further instructions in the diagnostic README.
1.   Make [[small, cohesive commits | GoodCommit]] with a [[good commit message | GoodCommitMessage]].

## After working on the diagnostic, before time runs out...

1.   Push your changes to your fork.

    ```sh
    git push -u origin
    ```

1.   [[Issue a pull request | PullRequest]] from your `response` branch to the upstream `master` branch.