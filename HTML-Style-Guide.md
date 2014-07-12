Deliberate HTML style can make markup easier to read and more git-friendly.

# General Guidelines
- Make sure tags always have values for required attributes (e.g., making sure to use the `alt` attribute for iamge)
- Never use the `style` attribute, always use a class instead.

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
