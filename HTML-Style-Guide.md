Deliberate HTML style can make markup easier to read and more git-friendly.

# Organizing Start Tags
Rule of thumb: single things get a single line, multiple things are separated into their own indented lines.

Start tags with zero or one attributes should occupy a single line.
```HTML
<a href="http://www.google.com/">
```

Start tags with two or more attributes should use indented newlines per attribute
- Every attribute gets its own indented newline.
- Element-specific attributes precede [global attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes) and each group is alphabetized.
- Attribute values that are lists have one item per indented newline and items are alphabetized.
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
