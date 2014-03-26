### Features in Expressions

In Hartley expressions,
a _feature_
is a _function object_
that knows how to retrieve
a specific piece of information
about the state of the subject.

For example:

```
assertThat(page, title(), is("Login Page"));
```

In this expression,
the `title()` method
returns a feature object
that knows how to retrieve a page's title.

### The Future and Java 8

Java 8 includes new syntax and new library classes to support functional programming.
The Java 8 library defines `Function`,
an interface with intent similar to `Feature`.

A future version of the Hartley library
will adapt its `Feature` interface to extend `Function`.
The expressions that currently take a `Feature` parameter
will instead take a `Function` parameter.

At that time,
Hartley _may_ deprecate its `Feature` interface.

