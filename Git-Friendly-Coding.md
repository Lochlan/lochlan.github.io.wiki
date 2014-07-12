Life with git is easier when you practice good habits.  Bad commits can make everything more difficult: merging, rebasing, reviewing code, and even just traversing code history can become a lot more difficult, or even nigh-impossible.

# General Tips

- Never work on the same feature branch as someone else.

    If you want to work with their branch's changeset, branch off their branch.

- Be aware of the development on other active feature branches.

    Organization is the key to avoiding merge conflicts.  Keeping feature branches on-topic can help.

- Don't commit to back up work

    The remote repo is a great way to back up your work, but that's not what git is for.  Scatterred diffs are harder to follow, so don't just `git commit` because it's 5 o'clock—make sure that every commit means something.

- Make each commit a cohesive "thought"

    Each commit should be as self-contained as possible: big enough to encapsulate a meaningful change, but not so big that there are too many changes to reasonably wrap your head around.  A good rule of thumb is to try to make commits that can be easily cherry-picked.  Being able to re-order or even remove commits is anothe good sign.

- Git commit messages should begin with a verb and use the present tense, to describe/reflect the action(s) taken when applying the commit.

    This is the [official recommendation](http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project) and it's how git writes generated commit messages.

# Improving Diffs
In git there is no such thing as modifying lines, you only add or remove them.  Put another way: single-character changes are full-line changes—e.g., modifying a minified file diffs the entire file.  If two divergent branches modify the same minified file it is impossible to merge without conflicts.  Writing "git-friendly" code means respecting git's mechanics by allowing it to only make necessary changes.


## How to Respect Git's Mechanics

### Every line should end with a newline character

    This means every file should have a blank line at the bottom.  Otherwise adding new lines to the end of the document gives you a diff on that last line (since you are adding the [EOL](http://en.wikipedia.org/wiki/Newline) character to it)

### Use trailing commas when available

Most modern languages support trailing commas.  Similar to the EOF newline, using trailing commas avoids an extra diff'd line when adding or removing an element from a list-like data structure.  When trailing commas are unavaiable, some people address the issue with preceding commas:
```JavaScript
var foo = {
    bar: 'first'
    , baz: 'second'
    , qux: 'third'
};
```
However, this style is unintuitive (and ugly) and still forces a two-line diff when adding or removing the first element—so the value of this technique is limited at best, and it's actually unhelpful in the worst-case.  Trailing commas and line breaks are the only silver bullet.  Looking at the following object, note that adding/removing a property anywhere in the object is always a single-line diff.

```JavaScript
var foo = {
    bar: 'first',
    baz: 'second',
    qux: 'third',
};
```

### Don't do too much on one line

Long lines of code should be avoided for the same reasons why minified files shouldn't be changed: single-character changes are full-line changes.  If you modify a single character in a minified file you diff the entire file.  If long lines of code are avoided, tiny changes have tiny effects.  Given something like this:
```
...
<div>
    <div class="foo bar baz">
        <span>
        ...
```
Removing the "`foo`" class will diff the whole line.  If it looked like this:
```
...
<div>
    <div
        class="
            foo
            bar
            baz
        "
    >
        <span>
        ...
```
...then we get to live in a world where we can remove `foo` on our branch, somebody can add a fourth `qux` class at the end, and everyone merges without any problems.

### Don't use comma-separated lists to avoid repeating keywords

Given the following variable declarations, removing the last element or adding an element to the end will always be a two line diff (and deleting bar and baz will be a four-line diff if you don't want foo hanging off the var keyword):
```JavaScript
var
    foo,
    bar,
    baz;
```
This, on the other hand, will never be a two-line diff:
```JavaScript
var foo;
var bar;
var baz;
```

### Rebase your feature branch to minimize diffs

The natural extreme here is to squash all commits on a feature branch before merging, although the downside there is lost history—which can become a real headache if a bug was introduced within a massive and unreadable squashed über-commit, since squashing a branch removes our ability to `git bisect`.

But even without going to that extreme, some rebasing can be beneficial.  A common scenario: you make a change, commit, do some other stuff, commit, revert your first change, and commit again.  Instead of letting the "flip flop" live in git history, you can move the revert commit to after the commit it reverts and squash both into the previous commit to totally delete those changes without disrupting those in-between commits.

