You can specify a _timeframe_ for each expression method
by inserting a [[ticker]] into the [[timeframe]] slot of the expression.
There are two general forms of expressions with timeframes,
one for boolean features
and one for other kinds of features:

    assertThat(page, title(), eventually(), is("Login Page"))
    assertThat(page, eventually(), is(loaded());

You implement the _[[eventually()|Eventually]]_ method
to return a [[ticker]]
to control the polling.

### Default Timeframe

By default,
_waitUntil()_ and _when()_ expressions
each use a [[default timeframe|Timeframe#default-timeframe]]
obtained by calling the user-defined _[[eventually()|Eventually]]_ method.
You implement the _eventually()_ method
to provide an appropriate default [[ticker]]
for the polled expressions.

    waitUntil(page, is(loaded())); // Implicitly uses the default timeframe
    when(page, is(loaded())).close(); // Implicitly uses the default timeframe

### Specifying a Timeframe

You can specify a timeframe
by supplying a [[ticker]]
in the [[timeframe]] slot of your expression.

If you insert a timeframe into an _assertThat()_ or _the()_ method,
the expression becomes polled instead of immediate:

    assertThat(page, eventually(), is(loaded())); // Polls until satisfied or timeout
    if(the(page, eventually(), is(loaded()))) { ... } // Polls until satisfied or timeout

You can use a timeframe other than the default
by inserting your own timeframe into the expression:

    waitUntil(page, within(10, SECONDS), is(loaded()));

**Note** that Hartley does not currently
include a _within()_ method,
but you can easily [[create one yourself|Within]].### Default Timeframe

### Omit _eventually()_ in _waitUntil()_ and _when()_ Expressions

In _waitUntil()_ and _when()_ expressions,
_eventually()_ is unnecessary.

These two expressions are equivalent:

    waitUntil(page, is(loaded())); // Implicitly uses the default timeframe
    waitUntil(page, eventually(), is(loaded())); // Explicitly uses the default timeframe

As are these two:

    when(page, is(loaded())).close(); // Implicitly uses the default timeframe
    when(page, eventually(), is(loaded())).close(); // Explicitly uses the default timeframe

In general,
omit _eventually()_ in these expressions.

