You can specify a _timeframe_ for each expression
by supplying a [[ticker]] in the [[timeframe]] slot of the expression.

    waitUntil(page, within(10, SECONDS), is(loaded()));
    when(page, within(10, SECONDS), is(loaded())).close();

If you insert a timeframe into an _assertThat()_ or _the()_ method,
the expression becomes polled instead of immediate:

    assertThat(page, eventually(), is(loaded())); // Polls until satisfied or timeout
    if(the(page, eventually(), is(loaded()))) { ... } // Polls until satisfied or timeout

### Two Forms

There are two forms of expressions with timeframes,
one for boolean features
and one for other kinds of features.

For boolean features,
the timeframe goes before the feature:

    assertThat(page, eventually(), is(loaded());

For other features,
the timeframe goes between the feature and the criteria:

    assertThat(page, title(), eventually(), is("Login Page"))


### Default Timeframe

By default,
_waitUntil()_ and _when()_ expressions
each use a default timeframe
obtained by calling the user-defined _[[eventually()|Eventually]]_ method.

Each of these expressions
implicitly calls _eventually()_
to obtain a default timeframe:

    waitUntil(page, is(loaded())); // Implicitly uses the default timeframe
    when(page, is(loaded())).close(); // Implicitly uses the default timeframe

### Other Timeframes

You can use a timeframe other than the default
by inserting your own timeframe into the expression:

    waitUntil(page, within(10, SECONDS), is(loaded()));

**Note** that Hartley does not currently
include a _within()_ method,
but you can easily [[create one yourself|Within]].

