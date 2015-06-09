Editing files in Github is easy, just **please make sure to do a pull request**.

### The tl;dr version: click the edit button on your file in Github and open a pull request.

## Editing Files

1. Go to our development branch in Github, currently [located here in the release-v2 branch](https://github.com/ImpactFlow/impactflow/tree/release-v2)

1. Find your file.  Here are some good places to look for template files:
    - Amplifier templates: [public/assets/javascripts/apps/user_dashboard_v2/home/templates/amplifier/messages](https://github.com/ImpactFlow/impactflow/tree/release-v2/public/assets/javascripts/apps/user_dashboard_v2/home/templates/amplifier/messages)

1. Click on the edit button: a pencil icon at the top of the file contents on the right side.  It is between the "Raw/Blame/History" buttons and a trash can.

1. Edit your file.  (Note that the "preview changes" tab does not work.)

1. Save your work but **please do not commit directly to the release-v2 branch**, please create a new branch and open a pull request.

1. Make a branch using this naming convention: "[Fix|Update] [the thing you fixed or updated]".  If you're closing an issue by doing this, feel free to add "closes ImpactFlow/impactflow_issues#[number]" to automatically close the issue  For example:
    `Fix spelling error, closes ImpactFlow/impactflow_issues#1043`

1. Click the big green button ("Propose file change").  I think there's another screen for the pull request where you can describe changes, just click through the rest of the flow and you're done.

## Code Review

Someone who isn't the author of the changes will review the code.  Even if your change seems really simple and silly, please give another member of the team a chance to review it.

Thanks for reading through this!  If you need help or have any thoughts or suggestions please talk to a member of the engineering team.