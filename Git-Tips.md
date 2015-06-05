# Making and Using a Feature Branch

```bash
# checkout master
git checkout master

# update the master branch from the remote repository
git pull origin master

# create a new feature branch and check it out
git checkout -b dev/foo-feature-branch

# do some work
echo "Hello, world!" > foo.txt

# add the files you modified
git add foo.txt
# or just add everything, including new and untracked files
git add -A

# commit, writing your commit message in the present tense
git commit -m "Add foo"

# push up, tracking the new branch from the origin
git push -u origin dev/foo-feature-branch
```

```bash
# see what files you've changed
git status

# see what lines you've changed
git diff

# look at your commit message history
git log
```

# Useful Commands

```bash
git cherry-pick $SOME_COMMIT
git rebase -i HEAD~3
git rebase master

# remove all untracked files
git clean -fd
```

# Tab Completion

For tab completion in OSX use the `bash-completion` package!

```bash
# install package
brew install git bash-completion

# source the bash completion script in your .bash_profile
echo '
if [ -f $(brew --prefix)/etc/bash_completion ]; then
    . $(brew --prefix)/etc/bash_completion
fi' >> ~/.bash_profile

# source .bash_profile in your active shells or make a new shell to use tab completion!
. ~/.bash_profile
```