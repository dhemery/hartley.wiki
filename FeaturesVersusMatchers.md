A quirk of the Hartley expression DSL
is that a boolean feature often
reads exactly like a Hamcrest matcher,
especially in assertions:

    List<Thing> myList = ...;
    assertThat(myList, is(empty()));    // Hamcrest assertion with matcher

    Glass myGlass = ...;
    assertThat(myGlass, is(empty()));   // Hartley assertion with boolean feature

A `Feature` is an object that retrieves some value from (or about) its subject.
In the terminology of functional programming
(which I wish I had used when I named this thing),
a Hartley feature is a _funciton_ from one type to another.
In Hartley expressions,
a feature is a function from the _subject_ of the expression
to some other type.
It takes the subject as its input
and produces a value based on the subject.

A `Matcher` is an object that determines whether its subject satisfies some criteria.
A matcher represents the criteria against which to evaluate its subjects.
It takes the subject as its input
and reports whether the subject satisfies the criteria represented by the matcher.

### Boolean Features Versus Matchers

Now things get even trickier.
Imagine a boolean feature for subjects of type S:

    Feature<S,Boolean> myFeature = ... ;

And imagine a matcher for subjects of type S:

    Matcher<S> myMatcher = ... ;

Each of these objects takes a subject of type S
and yields a boolean value based on the subject.

So what's the difference?
