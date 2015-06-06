# General Standards

- Four space indentation everywhere, always.  (Except where otherwise required, as in makefiles)
- No [code alignment](http://www.codealignment.com/Details.html) allowed.  It looks pretty, and sometimes it can help readability, but it often creates a maintenance burden.
- Do not limit line character length religiously, use your best judgement for readability.  Shoot for around 100 but don't be afraid to go over if it seems to make sense.


# Language-Specific
## JavaScript

- Name functions with camel case.
- Declare all variables at the top of a function to avoid [hoisting](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var#var_hoisting)-related [issues](http://www.adequatelygood.com/JavaScript-Scoping-and-Hoisting.html).
- Don't use the "[onevar](http://danhough.com/blog/single-var-pattern-rant/)" style of variable declaration, it isn't very git-friendly.
- Don't use [the singleton pattern](http://addyosmani.com/resources/essentialjsdesignpatterns/book/#singletonpatternjavascript).  Using closures for access control is a hack and [prototypal inheritance](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) is more memory efficient.
