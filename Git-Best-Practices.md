Bad commit habits can make some things more difficult: merging, rebasing, reviewing code, and traversing code history.  Practice good habits to help avoid annoyance

# General Tips

- Never work on the same feature branch as someone else, always branch off develop or master.

- Be aware of active development on other feature branches to help avoid the possibility of nightmarish conflicts.  If you think somebody else might be working with a file and you want to do a large refactoring on it, make sure to coordinate.

- Don't commit just to back up work, make each commit mean something

- Make each commit a cohesive "thought", big enough to encapsulate a meaningful change but small enough to understand quickly (as in, a few minutes).

Standards

- The first word should be a verb.  The most commonly used verbs are:
    - add
    - remove
    - change
    - upgrade
    - fix
    - move
- Use the present tense to describe the actions/tasks that are taken when applying the commit, per [the official recommendation](http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project).

# Squash commits for downstream changes to minimize diffs

The natural extreme here is to squash all commits on a feature branch before merging, although the downside there is lost history—which can become a real headache if a bug was introduced within a massive and unreadable squashed über-commit, since squashing a branch removes our ability to `git bisect`.

But even without going to that extreme (which, I should add, isn't by-itself unreasonable), some type of rebasing can be beneficial.  A common scenario:

    Commit A: You make a change.
    Commit B: You do some other stuff.
    Commit C: You remove or modify the change you made in commit A.

Instead of letting the "flip flop" live in git history you can remove it in two steps:

1. `git rebase -i HEAD~4` and re-order the commits to A, C, B order.
1. `git rebase -i HEAD~4` and squash C into A

You've now rewritten history, resulting in new A' and B' commits, making the diffs lighter and history more digestible for everybody downstream!

# Links

- [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) — Vincent Driessen's seminal article about his branching model, known as "gitflow."
- [Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows/) — A nice overview of some different workflow possibilities with git.
- [Commit Often, Perfect Later, Publish Once: Git Best Practices](http://sethrobertson.github.io/GitBestPractices/)
