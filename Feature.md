In Hartley expressions,
a _feature_
is a _function object_
that knows how to retrieve
a specific piece of information
about the state of the subject.

### Expressing Features in Hartley Expressions

In Hartley expressions,
features are often expressed
as _calls to factory methods_.
The factory method
creates the feature object and returns it.
The expression method
uses the feature object
to obtain the specific piece of state information
to evaluate.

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

