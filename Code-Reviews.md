1. Reviewers are not assigned, do code reviews whenever you have a free moment and it makes sense to do one.

1. When performing code review, please make sure that any changes meet at least these minimum standards:
	```
	    - [ ] If code behavior was changed, are there tests?
	    - [ ] Do the tests make sense?
	    - [ ] Do the tests pass?
	    - [ ] Does the code pass our automated lint & style checkers?
	    - [ ] Are variables, functions, classes, objects, and methods named clearly?
	    - [ ] Is the code idiomatic for the language?
	```
	_For clarity and ease of use, you can copy and paste the above template into GitHub comments, and check off each review item as you verify them. See [GitHub task lists](https://github.com/blog/1375%0A-task-lists-in-gfm-issues-pulls-comments)._

1. When the code review has been completed (the reviewer is finished making comments and the author is finished making changes) the reviewer can go ahead and merge the branch. Try to make sure that the code review has been open long enough that everyone on the team has had an opportunity to look at it.

1. If your code has been unreviewed for more than a day, you are encouraged to ask someone to review it.  (And if someone asks you to review their code, you are required to review it.)

1. Merging your own code is discouraged, but if your code has been unreviewed for more than 48 hours you are free to do so (but encouraged to ask someone else to review it).

# As an Author

* Always review your own code twice: before pushing and after making a pull request.

* Try to leave helpful comments about your code for reviewers, such as things they can skim or ignore, or explanations about confusing parts of the code.  Feel free to note anything you found strange, interesting, or otherwise worthy of mention or discussion.

* Break your commits up logically to make life easier on your reviewers.  Never put style changes and logic changes in the same commit.  If you add a feature and clean up code style, separate those two things into two commits.

## Attitude

* Be grateful towards your reviewers, they are helping you with your code.

* Don't be afraid to say no if a reviewer suggests a change you don't like.  Just make sure to consider the reviewer's suggestion in earnest and to explain why you have decided not to make the change.  

# As a Reviewer

[Blaise Pascal](http://qz.com/778767/to-tell-someone-theyre-wrong-first-tell-them-how-theyre-right/):
> When we wish to correct with advantage, and to show another that he errs, we must notice from what side he views the matter, for on that side it is usually true, and admit that truth to him, but reveal to him the side on which it is false. He is satisfied with that, for he sees that he was not mistaken, and that he only failed to see all sides. Now, no one is offended at not seeing everything; but one does not like to be mistaken, and that perhaps arises from the fact that man naturally cannot see everything, and that naturally he cannot err in the side he looks at, since the perceptions of our senses are always true.

* Try to avoid reviewing code outside of the author's diff unless there's a good reason.  The author is not required to change any lines they did not touch.

* Only reject a review or demand additional patches for incorrect or breaking changes.  Ask politely for all other changes.

* If a discussion is getting very long you should probably take it offline.  When that happens, make sure to capture the results of that discussion in the original code review thread.

* Don't drag code reviews out for a long time, nobody likes that.  Merging imperfect code is preferable to excessively long code review cycles. 

* As long as nothing breaks it's ok if the code isn't perfect 100% of the time.  It's ok to accept some tech debt if you also do pay it down.

## Attitude

* Always assume that the author knows what they're doing.  Maybe the author's approach isn't wrong, perhaps you are confused or missing something.

* Be direct and upbeat.  Do not be patronizing.  Rudeness is toxic to the code review process.

* Try to find merit in all ideas.  If somebody uses a different approach than the one you're used to, try to find its advantages.

* Be a grateful peer: make sure to thank authors when you notice that they've improved their habits or are continuing to work towards continual changes/refactoring efforts.