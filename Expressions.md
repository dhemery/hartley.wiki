The Hartley library includes an domain specific language (DSL) for evaluating boolean conditions, and taking action depending on whether the conditions are satisfied.
I designed this DSL to make it easy to express the kinds of evaluations
that I write over and over in test automation code.

 * [Asserting](Assert That) that a condition is satisfied
 * [Evaluating](The) whether a condition is satisfied
 * [Waiting until](Wait Until) a condition is satisfied
 * [Taking action when](When) a condition is satisfied

### Parts of a Condition

You specify the condition in several parts:

 1. A **subject**, an object about which the expression will make an evaluation.
 2. The particular **feature** of the subject to evaluate.
 3. The **criteria** of satisfaction.

For example:

    assertThat(page, title(), is("Login Page"));
    if(the(page, title(), is("Login Page"))) { ... }
    waitUntil(page, title(), is("Login Page"));
    when(page, title(), is("Login Page)).close();

For each expression:

 * The subject is _page_.
 * The feature being evaluated is the _title_ of the page.
 * The condition is satisfied if the title _is (equal to) "Login Page".

#### Shorthand for Boolean Features

If the value of the feature is boolean,
you can omit the criteria:

    assertThat(button, is(visible());
    if(the(button, is(visible())) { ... }
    waitUntil(button, is(visible()));
    when(button, is(visible()).click();

### Immediate and Polled Expressions

The `the()` and `assertThat()` methods,
by default,
evaluate their conditions immediately,
without polling.
In Hartley terminology, these are called _immediate_ expressions.

The `waitUntil()` and `when()` methods
form _polled_ expressions.
Each _polls_ the condition until either it is satisfied
or a poll timer expires.

By default,
the `waitUntil()` and `when()` methods
each use a [[Ticker]] object
obtained by calling the `eventually()` method
which you implement
to provide an appropriate default ticker.

### Specifying Timeframes

You can specify a _timeframe_ for each style of expression
by inserting a [[Ticker]] into the expression.
There are two general forms,
one for boolean features
and one for other kinds of features:

    assertThat(page, title(), eventually(), is("Login Page"))
    assertThat(page, eventually(), is(loaded());

You implement the `eventually()` method
to return a ticker
to control the polling.

If you do not specify a timeframe when you call `waitUntil()` or `when()`,
the method calls `eventually()` to obtain the default ticker.
So these two expressions are equivalent:

    waitUntil(button, is(visible()));
    waitUntil(button, eventually(), is(visible()));

To specify a different timeframe,
write a nicely named factory method that produces a ticker,
and call that in your expression.
A good name for the factory method is _within_:

    waitUntil(button, within(10, SECONDS), is(visible()));
    waitUntil(page, title(), within(10, SECONDS), is("Login Page"));

Note that the Hartley Library does not currently include a `within()` method.
However, [it is easy to write one](Within).