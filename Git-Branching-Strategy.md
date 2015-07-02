1. Create a feature branch off `develop` with a name prefixed by `dev/`—e.g. `dev/fix-foo-feature`.

1. Right before you submit a pull request, make sure that you rebase off `develop` and are current as of the time of the pull request's submission.

1. Once a pull request is opened do not rebase your branch, respect all downstream users.  (A "five minute rule" applies at the dev's discretion: if you can reasonably assume nobody has viewed your pull request yet—no Trello card has moved into the "in review" column—force pushing is allowed.)

1. Branches are merged into develop.  Changes to develop are automatically pushed to staging.

1. Develop is fast-forward merged into master.  Changes to master are automatically pushed to production.