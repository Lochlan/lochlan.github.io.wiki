# Makefiles for Everything!

Just because Makefiles are intended for building C programs doesn't mean you can't use them to build other things!  This article will focus on Make as it pertains to web projects, although most of the information is applicable in any context where you want to do some sort of compilation.

## What's so Great about Make?

Without considering alternatives, here are a few good things about Make:

- Make has been around forever

    It's battle tested and has a stable API.  Using different versions rarely causes issues since basically nothing has changed in a decade.

- Make is ubiquitous

    Every Unix and Linux machine, including your deploy boxes, will have some version of Make pre-installed.

- Make is simple and accessible

    Recipes are run in the shell, so if you know how to run your build tools in the shell you know how to run them in your Makefile.  As long as you know to indent your recipes with tabs (this seems to frequently trip people up) it's pretty easy to rapidly construct a functional Makefile without really knowing what you're doing.

- Make is language agnostic

    Even though it's really made for C, the target-prerequisite-recipe abstraction is very flexible.  You get to set up arbitrary commands (recipes) for building your targets, and your targets can be dependent on whatever you need them to be.

# How to Use Make

Name a text file `Makefile`, make sure you use **tabs** and **not spaces** to indent recipes, and invoke from the shell with `make` to run the target at the top of the file

## The Simplest Way to `make`

One simple way to organize a Makefile is to use it as a common interface for commands run in the shell, looking something like this:

```Make
all:
	foo-compiler src/project.src --out build/project.out

test:
	foo-test-runner project-test-settings.config
```

It's awesome how this just works when you need it to, and sometimes this is what you want: a set of shell-scripts with a nice interface, basically.

However, this is an inefficient way to set up a build system.  Running the above makefile will compile every single time, whether or not the source has changed.  Over a large number of builds this can become an enormous time sink.

## Setting up Dependencies

```Make
all: build/project.out

build/project.out: src/project.src
	foo-compiler src/project.src --out build/project.out
```

If build/project.out does not exist, or if it has an older timestamp than src/project.src, invoking `make` will run the recipe.  If build/project.out exists and it is newer than src/project.src, invoking `make` does nothing.

# Common Patterns

These are some useful patterns when constructing a Makefile.

## Faux Built Files and Unconvensional Dependencies

Let's say that you only want to re-run tests when source files change.  Unlike compiling, testing doesn't produce any file output, so there's no built file to compare our source's timestamp with.  The solution, then, is to artifically produce a built file for doing this comparison.  I like to put these files in a directory called "makedeps", which is also where I store autoprerequisites.

```Make
test: makedeps/test.d

makedeps/test.d: src/project.src
	mkdir -p $(@D)
	foo-test-runner project-test-settings.config
	touch $@
```

The key here is to leverage the timestamp relationship between targets and prerequisites with `touch`.  This is most useful for build dependencies.

# Makefile Best Practices

## Standard Targets

Having standard targets accross projects makes life much easier.

A good place to start are [the GNU Coding Standards standard targets](http://www.gnu.org/prep/standards/html_node/Standard-Targets.html)—although if you're not writing a unix package in C these guidelines start to fall apart a bit.  The common targets I use are `all`, `build`, `clean`, `install` (for moving files to production on the deploy box), `lint`, and `test`.

## Pattern Rules for Files

Custom targets should depend on built files as their prerequisites, and those built files should have corresponding [pattern rules](https://www.gnu.org/software/make/manual/html_node/Pattern-Rules.html) with recipes that contain the commands for constructing the built file.  For example:

```Make
all: build/project.out

build/%.out: src/%.src
	foo-compiler $< --out $@
```

After the initial compilation make will only rebuild if src/project.src has a newer timestamp than build/project.out _or_ if build/project.out is deleted.

Note the use of [automatic variables](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html) to refer to the target and prerequisite values.  Also note that this rule is applicable for files of any name as long as they fit the pattern, thus the file rule is highly portable and only the prequities for a target need change to modify what files are being built.

## Keep It Basic and Don't Supress Output

One stylistic pattern I've seen more than once are recipes that suppress output but echo human-readable output that represents what's happening.

```Make
happy/happy.txt:
	@ echo 'creating happy directory...'
	@ mkdir -p happy
	@ echo 'writing happy file...'
	@ echo "happy happy joy joy" > happy/happy.txt
```

There's no doubt about it, this produces the most human-readable output.  It's very pretty versus the alternative.  But unless your build system is doing something extraordinarily short and simple, your output is probably flying by quickly during the build.  A human who wants to review that output is likely to get more information from the actual output of the commands entered than from your custom messages.  So not only is it simpler to let recipes remain unsupressed, it's more useful as well.

If you dont want to see the recipe echoing [you can turn it off with the `--silent` flag](https://www.gnu.org/software/make/manual/html_node/Echoing.html#Echoing).

# Highly Reusable Recipes

For now these live here, although they probably belong elsewhere (perhaps in a repo).

Node modules

```Make
node_modules: package.json
	npm install
	touch $@
node_modules/%: node_modules
	touch $@
```

Virtualenv

[Virtualenv and Makefiles](http://blog.bottlepy.org/2012/07/16/virtualenv-and-makefiles.html)

Gemfile

```Make
makedeps/gemfile.d: Gemfile
	mkdir -p "$(@D)"
	bundle install
	touch $@
```

Travis Lint

```Make
makedeps/travis-lint.d: .travis.yml makedeps/gemfile.d
	travis-lint
	touch $@
```

# Improving Makefile Performance

Here are some tips for improving Makefile performance.  Run `make --debug` to see the effects of these changes.

1. **Run recipes in parallel**

    If you're building on a multi-core machine and recipes are written in a way that allows parallel execution, using the `--jobs` option (e.g., `make -j 4`) can make building go much faster.

1. **Turn off built-in implicit rules**

    Make includes a lot of [built-in implicit rules](https://www.gnu.org/software/make/manual/html_node/Catalogue-of-Rules.html) turned on by default.  Some or all of them will be irrelevant to your project, so you might as well turn them off!  To do so, add `MAKEFLAGS = --no-builtin-rules` to your makefile. (Alternatively you can run make with the `--no-builtin-rules` option or set a `MAKEFLAGS` environment variable.)

1. **Delete default suffixes**

    The [GNU docs says](https://www.gnu.org/software/make/manual/html_node/Suffix-Rules.html) that using the `--no-builtin-rules` flag should empty the default list of suffixes, but I have found that you'll also need to write a `.SUFFIXES` rule with no prerequisites to completely remove built-in implicit rules.

1. **Declare phony targets**

    [Using phony targets improves performance](https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html) by skipping implicit rule searches for those targets.

More here:
Robert Mecklenburg, "[Improving the Performance of make](http://www.oreilly.com/openbook/make3/book/ch10.pdf)," in _Managing Projects with GNU Make, Third Edition_,  O’Reilly Media, Inc., November 2004.

