HTML is simple but cluttered.  Formatting markup in a more formalized and structured way can improve readability and [[make the code more git-friendly|Git-Friendly-Coding]].

# General Guidelines
- Make sure tags always have values for required attributes (e.g., making sure to use the `alt` attribute for iamge)
- Never use the `style` attribute, always use a class instead.
- Never use HTML comments, use template comments (for whatever template system is surely being used).

# Organizing Start Tags
Rule of thumb: single things get a single line, multiple things are separated into their own indented lines.

Start tags with zero or one attributes should occupy a single line.
```HTML
<a href="http://www.google.com/">
```

Start tags with two or more attributes get broken up into multiple lines.
- Every attribute gets its own indented line
- Element-specific attributes precede [global attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes), and each group is alphabetized.
- If an attribute's value can be a list of any length and the list contains two or more items, each item gets its own indented line and items are alphabetized.
```HTML
<a
    href="http://www.google.com/"
    target="_blank"
    class="
        clearfix
        js-google_link
        right
    "
    data-foo="bar"
    title="a popular search engine"
>
```

# Blank Lines

Blank lines can be optionally used to separate elements on the same hierarchical level, and should never be used between indented lines.  E.g.,

```HTML
<section>
    <header>
        <h1>Hello, World!</h1>

        <div>
            <time>January 1, 1970</time>
        </div>
    </header>

    <hr>

    <div>
        <h2>Three Stooges</h2>

        <ul>
            <li>Moe</li>

            <li>Larry</li>

            <li>Curly</li>
        </ul>

        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus cursus in libero nec blandit.</p>

        <p>Proin aliquet nec erat quis cursus. Ut sed neque tellus. In non nunc quis mi blandit fermentum. Fusce interdum purus ac metus porttitor, eu venenatis urna mattis.</p>
    </div>
</section>
```

# Links
- https://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml