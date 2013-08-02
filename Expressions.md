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

  - You express each condition
    [[PartsOfACondition|in terms of parts]]:
    subject, feature, and criteria.
  - You can opitionally [[SpecifyingTimeframes|specify a timeframe]]
    over which to evaluate the condition.
  - If [[BooleanFeature|the feature yields a boolean value]],
    you may omit the criteria from the expression.
  - You typically supply
    the [[feature]], [[timeframe]], and [[criteria]].
    (and sometimes the [[subject]])
    by calling [[FactoryMethods|factory methods]]
    whose names are specifically chosen
    to make them read nicely in the expressions.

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

By default,
the `waitUntil()` and `when()` methods
each use a [[Ticker]] object
obtained by calling the user-defined `eventually()` method.
You implement the `eventually()` method
to provide an appropriate default ticker
for the polled expressions.

You can specify a timeframe
by supplying a ticker
in the [[ConditionSyntax|timeframe slot of your expression]].
