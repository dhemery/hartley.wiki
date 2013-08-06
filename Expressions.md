The Hartley library includes a domain specific language (DSL)
for evaluating boolean conditions,
and taking action depending on whether the conditions are satisfied.
I designed this DSL
to make it easy to express the kinds of evaluations
that I write over and over in test automation code.

 * [[Assert that|AssertThat]] a condition is satisfied
 * [[Evaluate whether|The]] a condition is satisfied
 * [[Wait until|WaitUntil]] a condition is satisfied
 * [[Take action when|When]] a condition is satisfied

Example expressions:

    assertThat(page, title(), eventually(), is("Login Page"));
    if(the(page, title(), is("Login Page"))) { ... }
    waitUntil(loginPage, is(loaded()));
    when(loginPage, is(loaded())).submitCredentials(USERNAME, PASSWORD);

### Additional Details about the Syntax

**Parts of a condition.**
You express each condition
[[in terms of parts|ConditionSyntax]]:
subject, feature, and criteria.
You can opitionally specify a [[timeframe]]
over which to evaluate the condition.

**Factory methods.**
You typically supply
the [[feature]], [[timeframe]], and [[criteria]].
(and sometimes the [[subject]])
by calling [[factory methods|FactoryMethods]]
whose names are specifically chosen
to make them read nicely in the expressions.

**Shorthand for boolean features.**
If [[the feature yields a boolean value|BooleanFeature]],
you may omit the criteria from the expression.

**Polled and immediate expressions.**
Each expression is either
an _[[immediate expression|ImmediateExpressions]]_
or a _[[polled expressions|PolledExpressions]]._
An immediate expression evaluates the condition immediately,
without polling.
A polled expression polls the condition
-- that is, it evaluates the condition repeatedly --
until either the condition is satisfied
or a timer expires.

**Explicit and default timeframes.**
You can explicitly specify a timeframe
for each style of expression.
Each style of expression has a default timeframe
that it uses if you do not specify a timeframe.

### Immediate and Polled Expressions

By default,
the `the()` and `assertThat()` methods
evaluate their conditions immediately,
without polling.
In Hartley terminology,
these are called _immediate_ expressions.

The `waitUntil()` and `when()` methods
form _polled_ expressions.
Each _polls_ until either the condition is satisfied
or a poll timer expires.

See 
    if(the(page, is(loaded())) { ... } // Evaluates immediately
    assertThat(page, is(loaded())); // Evaluates immediately

The `waitUntil()` and `when()` methods
form _polled_ expressions.
Each _polls_ until either the condition is satisfied
or a poll timer expires.

    waitUntil(page, is(loaded())); // Polls until satisfied or timeout
    when(page, is(loaded())).close(); // Polls until satisfied or timeout

By default,
the `waitUntil()` and `when()` methods
each use a [[ticker]]
obtained by calling the user-defined `eventually()` method.
You implement the `eventually()` method
to provide an appropriate default ticker
for the polled expressions.

These two expressions are equivalent:

    waitUntil(page, is(loaded())); // Implicitly uses the default timeframe
    waitUntil(page, eventually(), is(loaded())); // Explicitly uses the default timeframe

And these two expressions are equivalent:

    when(page, is(loaded())).close(); // Implicitly uses the default timeframe
    when(page, eventually(), is(loaded())).close(); // Explicitly uses the default timeframe

You can specify a timeframe
by supplying a ticker
in the [[timeframe]] slot of your expression.
