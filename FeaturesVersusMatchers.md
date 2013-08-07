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
a Hartley feature is a _function_ from one type to another.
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

### Evaluating Volatile Features

<!--
The point of features
is to allow evaluating a volatile feature
without violating
the design principles of matchers.

1. Let the matcher fetch the value.

Problem:
Describing a mismatch
evaluates the subject a second time.
If the subject changes
between evaluations,
the mismatch description
may not describe the initial evaluation.
It may even be the case
that the description
appears to describe satisfaction of the criteria.

Problem:
This also violates the principle
that matching should be inexpensive.

2. Have the matcher retain the fetched value.

Problem: This violates the key design principle
that matchers should be immutable.
Given that a matcher is an object,
a single matcher object can be in use
in multiple places
(including multiple threads)
at the same time.
Here's a troublesome scenario:

 1. The matcher is asked to evaluate subject 1.
    It fetches the value of the volatile feature
    and remembers the value.
 1. The matcher is asked to evaluate subject 2.
    It fetches the value of the volatile feature
    and remembers the value
    discarding the value from subject 1.
    It reports a mismatch.
 3. The matcher is asked to describe the mismatch
    for subject 1,
    but it uses the feature from subject 2
    in its description.

3. Have the matcher retain a map
   of feature value keyed by subject.

Problem:
Retains values long after they are needed.
-->
