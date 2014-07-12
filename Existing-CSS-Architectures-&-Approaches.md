It is extremely hard to keep the front-end sane on a large website.  There are a few popular approaches to structuring CSS and HTML in a scalable way for big applications.

# [Atomic Design](http://bradfrostweb.com/blog/post/atomic-web-design/)

- Atoms — elements
- Molecules — components
- Organisms — widgets
- Templates — partial templates
- Pages — page templates

# [BEM — Block, Element, Modifier](http://bem.info/method/)

BEM has really verbose and recognizable syntax, featuring double hyphens and double underscores as separators in class names.

# [OOCSS — Object Oriented CSS](https://github.com/stubbornella/oocss/wiki)

OOCSS has two basic rules:

1. Separate structure and skin
1. Separate container and content

Two problems with this approach are the lack of child selectors and "too many classes."

Losing child selectors is hugely beneficial in that it eliminates unpredictability.

By separating structure and skin, and as a consequence of not having child selectors, OOCSS naturally lends itself to a style of markup whereby elements will have a lot of classes.  Although this isn't inherently problematic, elements with a lot of classes can be hard to detangle.

# [SMACSS — Scalable and Modular Architecture for CSS](http://smacss.com/)

SMACSS is all about categorizing CSS rules so that they layer and cascade well.