Sharing data between Sass and JavaScript might be convenient.  Probably the best application is accessing Sass breakpoints in JavaScript at runtime.  Given that JavaScript is known for its ability to access and manipulate CSS, it's easy to come up with ways to access data exposed by Sass.  But, before we ponder any possible mechanisms, let's address the elephant in the room:

Exposing Sass data for consumption by JavaScript code sounds like a horrible hack, or even a pandora's box of coding horror.  The primitive mechanics of CSS are the limiting factor.

Let's also ask ourselves:
- What does integrating JavaScript and Sass solve for us that we can't do already?
- What Sass variables might be useful to JavaScript?

Knowing more about Sass variables here would help, namely: what types and data structures are available; and how are Sass variables be used, what are some good and typical usage patterns?

# Accessing Sass data from JavaScript
## Applications

**Useful Sass variables:**
- Breakpoints

    Sometimes you need front-end JavaScript to give differing results based on viewport size. In such a scenario it would be convenient to access these values from a single place, which means your .  This is probably most applicable in the context of a front-end framework like Foundation or Bootstrap.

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