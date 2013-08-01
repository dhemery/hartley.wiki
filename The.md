The `the()` method returns `true` or `false` to indicate whether a condition is satisfied.
It is useful primarily in `if` statements:

    if(the(button, is(visible()))) { ... }
    if(the(page, title(), is("Login Page"))) { ... }

### Polling

By default, the `the()` method evaluates the condition immediately.

You can insert a ticker into your expression
to poll until
either the condition is satisfied
or the ticker expires:

    if(the(button, eventually(), is(visible()))) { ... }
    if(the(page, title(), within(10, SECONDS), is("Login Page))) { ... }

If the condition is satisfied within the timeframe,
`the()` returns `true`.
If the ticker expires before the condition is satisfied,
`the()` returns `false`.

### Hey Emery, why did you call it `the()`?

I struggled mightily with the name of this method.
Primarily I wanted a name that would read nicely:

 * In conditional statements such as `if` and `while`
 * In the context of a wide range of subjects, features, and criteria.

I considered `valueOf()`.
This reads nicely when the condition
is expressed as _subject, feature, criteria_:

    if(valueOf(page, title(), is("Login Page"))) { ... }

But it reads poorly
when the condition is expressed as _subject, boolean-feature_:

    if(valueOf(button, is(visible()))) { ... }

So far,
in the hundreds of expressions where I want a boolean result,
`the()` reads perfectly.