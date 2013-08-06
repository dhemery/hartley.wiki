A _polled_ expression
polls until either the condition is satisfied
or a poll timer expires.

The _[[waitUntil()|WaitUntil]]_ and _[[when()|When]]_ expressions
are always polled.

    waitUntil(page, is(loaded())); // Polls until satisfied or timeout
    when(page, is(loaded())).close(); // Polls until satisfied or timeout

The _[[assertThat()|AssertThat]]_ and _[[the()|The]]_ expressions
are polled
only if they [[specify a timeframe|PolledExpressions#specifying-a-timeframe]].

### Default Timeframe

By default,
the _waitUntil()_ and _when()_ methods
each use a default timeframe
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
but you can easily [[create one yourself|Within]].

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

