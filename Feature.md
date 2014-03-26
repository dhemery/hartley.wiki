In Hartley expressions,
a _feature_
is a _function object_
that knows how to retrieve
a specific piece of information
about the state of the subject.
The expression then evaluates
this specific piece of state information.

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

### Creating New Features

You create a new feature
by defining a class
that implements the `Feature<S,F>` interface.

The `S` type parameter
identifies the type of subject
that this feature applies to.

The `F` type parameter
identifies the type of value
retrieved by the feature object.

There are two methods for you to define:

 * `of(S subject)`:
    This method retrieves the value of the feature
    from the given subject.
 * `describeTo(Description description)`:
    this method describes the feature
    for use in Hartley's diagnostic messages.

For example:

```
public class PageTitle implements Feature<HtmlPage,String> {
    @Override
    public String of(HtmlPage page) {
        page.getTitle();
    }

    @Override
    public void describeTo(Description description) {
        description.appendText("title");
    }
}
```

The `of()` method
takes an `HtmlPage`
retrieves the title
of the page passed to it.

The `describeTo()` method
describes the feature
simply by appending the name of the feature (`"title"`)
to the `description` object
that is passed to it.
The Hartley assertion and polling expressions
include this name
in the diagnostic messages they create.

### A Helper Class for Creating Features

Hartley's abstract `NamedFeature<S,F>`
includes an implementation of the `describeTo()` method.

```
public class PageTitle extends NamedFeature<HtmlPage,String> {
    public PageTitle() {
        super("title");
    }

    @Override
    public String of(HtmlPage page) {
        page.getTitle();
    }
}
```

The `NamedFeature<S,F>` class
can help reduce the boilerplate even further
when you write factory methods for features.

### Factory Methods for Features

Typically,
you express a feature
by calling a nicely named factory method:

```
assertThat(page, title(), is("Login Page");
```

The factory method
creates the feature object:

```
public static Feature<HtmlPage,String> title() {
   return new PageTitle();
}
```

### Anonymous Feature Classes

You need not define a class for a feature.
You can write your factory method
to create an anonymous implementation
of `Feature<S,F>`.

Most of the time
I use `NamedFeature<S,F>` for this,
because that relieves me of the need to implement `describeTo()`:

```
public static Feature<HtmlPage,String> title() {
    return new NamedFeature<HtmlPage,String>("title") {
        @Override
        public String of(HtmlPage page) {
            return page.getTitle();
        }
    };
}
```

I define named feature classes
only when the implementation becomes
more complex than this example.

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
