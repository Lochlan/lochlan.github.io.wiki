Writing "Git-friendly" code means respecting git's mechanics by allowing it to only make necessary changes.

In git there is no such thing as modifying lines, you only add or remove them.  Put another way: single-character changes are full-line changes—e.g., modifying a minified file diffs the entire file.  If two branches modify the same minified file there will be a merge conflict.  

# Respecting Git's Mechanics

## Add a newline at the end of every file

If every file has a blank line at the end then every line in that file ends with a newline character.  If you don't do this then adding additional lines to a file yields a diff on the old last line, since you are adding the [EOL](http://en.wikipedia.org/wiki/Newline) character to it.

## Use trailing commas when available

Most modern languages support trailing commas.  Similar to the EOF newline, using trailing commas avoids an extra diff'd line when adding or removing an element from a list-like data structure.  For example:

```JavaScript
var foo = {
    bar: 'first',
    baz: 'second',
    qux: 'third',
};
```

Note that adding a key/value into the `foo` object is a one-line diff.

### Don't do too much on one line

Always remember that single-character changes are full-line changes.  Given something like this:
```HTML
...
<section class="row">
    <div class="js-fooBarHandler is-baz qux_container-spicy small-12 medium-6 column" data-foo-bar="hello, world!">
        <span>
        ...
```
Changing `qux_container-spicy` to `qux_container-mild` will diff the whole line.  If the HTML looked like this:
```HTML
...
<section class="row">
    <div
        class="
            js-fooBarHandler
            is-baz
            qux_container-spicy
            small-12
            medium-6
            column
        "
        data-foo-bar="hello, world!"
    >
        <span>
        ...
```
...then we get a much more concise diff when working with this code.  This has two immediate benefits:
1. It makes the history more readable, which is nice if unexciting.
2. We drastically reduce the possibility of merge conflicts between two branches touching this element

Excessive newlines will reduce readability at a certain point.  Determining when it's appropriate to use this style should be based on: the number of things on the line; the total character length of the line; and a best guess of how frequently this line will be altered. 

### Embrace repeating keywords, don't avoid them with comma-separated lists

For myself this really means "don't use the single-var style in JavaScript" although you can do similar things in other languages, such as C.  Given the following variable declarations, removing the last element or adding an element to the end will always be a two line diff:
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
#### JavaScript-specific aside:

The single-var style in JavaScript probably became popular thanks to Douglas Crockford's seminal [JSLint](http://www.jslint.com/) tool, which yells at you if you don't do this.  From the JSLint site:
> In languages with block scope, it is usually recommended that variables be declared at the site of first use. But because JavaScript does not have block scope, it is wiser to declare all of a function's variables at the top of the function. It is recommended that a single var statement be used per function.

Declaring variables at the top of a function is a good thing can prevent annoying [hoisting](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var#var_hoisting) issues, but does not preclude using multiple vars.
