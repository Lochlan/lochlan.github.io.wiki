Bad commit habits can make some things more difficult: merging, rebasing, reviewing code, and traversing code history.  Practice good habits to help avoid annoyance

# General Tips

- Never work on the same feature branch as someone else, always make your own branch.

- Be aware of active development on other feature branches to help avoid the possibility of nightmarish conflicts.  If you think somebody else might be working with a file and you want to do a large refactoring on it, make sure to coordinate.

- Don't commit just to back up work, make each commit mean something

- Make each commit a cohesive "thought", big enough to encapsulate a meaningful change but small enough to understand quickly (as in, a few minutes).

# Standards

## Committing

- When moving a file, always start with a commit that does nothing but move the file.  Never move a file and edit it in the same commit.
- Never commit a built file to the repo.
- Work to make diffs lighter and history more digestible for everybody downstream, try not to add noise to version control history.

## Writing commit messages
- The first word should be a verb.  The most commonly used verbs are:
    - add
    - remove
    - change
    - upgrade
    - fix
    - move
- Use the present tense to describe the actions/tasks that are taken when applying the commit, per [the official recommendation](http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project).

# Links

- [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) — Vincent Driessen's seminal article about his branching model, known as "gitflow."
- [Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows/) — A nice overview of some different workflow possibilities with git.
- [Commit Often, Perfect Later, Publish Once: Git Best Practices](http://sethrobertson.github.io/GitBestPractices/)
