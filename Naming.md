Naming is hard!

Some things that need to be named:
- variables
- functions
- files
- directories
- projects

# Is naming important?
The astute reader expects an answer ranging from "yes" to "it depends."

What's the cost-benefit?  There's a greater up-front cost to thinking about naming versus not caring—but modern software processes invest money in development to reduce maintenance costs.  The benefits of good naming depend on context.

Programmers can often be found advocating "good" naming, and it would be absurd to suggest using "bad" naming.  I haven't heard anyone argue in-favor of apathy, but that is the danger, the slippery slope that can cause problems later.

Names are symbolic, their value derives from their ability to represent.  Naming doesn't affect mechanics in a programmatic sense, so for the purposes of computation naming is not important.  But names aren't _for_ a compiler or interpreter—they're for people.  And not just any people, but _other_ people.

REST is a great example of the benefits of good naming through convention.  It's intuitive to GET, PUT, POST, or DELETE an object (or a collection of them) because the semantics are very accessible.  An external API endpoint path of `/api/member/preferences/new-password` is almost-certainly something you POST to, even though the intuitive semantic interaction would be to "get" a new password.

What are the contexts in which naming is more or less important?  Let's say you're a web developer creating an external REST API and you're expecting a wide range of custom-built clients.  A well-built external REST API uses HTTP methods semantically to interact with collections and models, so the bare-minimum here is making sure your endpoints make sense in that context.  If you're writing small internal component of whatever produces that API—let's say it's something really minor, perhaps even to be removed later—agonizing over naming has a poor cost-benefit.

In CSS, naming is basically all you have, so it's everything.

- Does the name represent the underlying abstraction?  Is it semantic?
- Is it easy to understand the name's representation quickly?  Can it be quickly and efficiently parsed without thinking?

# Good naming
Good naming begins with a thoughtful and well-defined naming convention followed by rigorous enforcement of it.  

Some characteristics of a good naming convention:
- Consistent
- Scalable
- Self-Documenting
- Semantic

# Meaning

Convention is a powerful tool.  If shown three variables:
MAX_VALUE, i, item_count

You will probably assume that these are a constant, a loop iterator, and a variable.  You might also guess they're all integers.  But these strings are valid names for a whole host of things in a huge number of languages.

# Hard Naming Problems

Deciding between options, settings, properties, configuration, preferences:
http://stackoverflow.com/questions/2074384/options-settings-properties-configuration-preferences-when-and-why

# Links
**Related articles**
- http://tombarta.wordpress.com/2008/04/08/variable-names-matter/
- http://c2.com/cgi/wiki?GoodVariableNames
- http://blog.stephenwolfram.com/2010/10/the-poetry-of-function-naming/
