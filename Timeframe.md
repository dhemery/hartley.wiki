You can specify a _timeframe_ for each style of expression
by inserting a [[Ticker]] into the [[timeframe]] slot of the expression.
There are two general forms of expressions with timeframes,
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
