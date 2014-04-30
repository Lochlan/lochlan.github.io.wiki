Sometimes it's necessary to access data with JavaScript that originated as Sass variables.  Or at least it *sounds* like it might be convenient.

# Applications
What does this solve for us that we can't do already?  What Sass variables might be useful to JavaScript?  Knowing more about Sass variables here would help, namely: what types and data structures are available; and how should Sass variables be used?

**Useful Sass variables:**
- Breakpoints

    Breakpoint values can be used to create viewport-specific JavaScript.  This is probably most applicable in the context of a front-end framework like Foundation or Bootstrap.

There may be other useful variables as well.  (Could arrays be useful?)

To further understanding, let's explore and discuss Sass variables that we aren't interested in.  Disclaimer: relative usefulness will, of course, depend on the application.

**Useless (or improbably-useful) Sass variables:**
- Any property of an element

    Getting data from DOM elements is inherently messy, so avoiding doing so seems appealing.  However, getting an element's properties from Sass variables risks stale data: an element's current styles may have changed due to additional CSS or JavaScript DOM manipulation.

# Mechanics
Here are some ideas about how to pass data between CSS and JS.

- Encapsulate data in a CSS class (probably with the `content` property) attached to some element.

    Some advocate using `body::before` to store data, which I am wary of.

# Links
- http://css-tricks.com/making-sass-talk-to-javascript-with-json/
- http://sawyerhollenshead.com/writing/css-tips-and-techniques/