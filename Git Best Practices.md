Bad commits can make everything more difficult: merging, rebasing, reviewing code, or even just traversing code history.  Life with git is easier when you practice good habits.

# General Tips

- **Never work on the same feature branch as someone else.**

    If you want to work with an existing feature branch, either branch off of it or merge it into your own feature branch.

- **Be aware of active development on other feature branches.**

    Organization is the key to avoiding merge conflicts.  Keeping feature branches on-topic can help.

- **Don't commit to back up work**

    The remote repo is a great way to back up your work, but that's not what git is for.  Scatterred diffs are harder to follow, so don't just `git commit` because it's 5 o'clock—make sure that every commit means something.

- **Make each commit a cohesive "thought"**

    Each commit should be as self-contained as possible: big enough to encapsulate a meaningful change, but not so big that there are too many changes to reasonably wrap your head around.  A good rule of thumb is to try to make commits that can be easily cherry-picked.  Being able to re-order or even remove commits is anothe good sign.

- **Git commit messages should begin with a verb and use the present tense, to describe/reflect the action(s) taken when applying the commit.**

    This is the [official recommendation](http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project) and it's how git writes generated commit messages.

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
