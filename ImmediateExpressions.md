An _immediate_ expression evaluates its condition immediately,
without [[polling|PolledExpressions]].

Of the four styles of expressions,
only _[[assertThat()|AssertThat]]_ and _[[the()|The]]_
have immediate forms.
Each of these expressions
evaluates the condition immediately,
without polling:

    assertThat(button, is(visible());
    assertThat(page, title(), is("Login Page"));
    if(the(button, is(visible()))) { ... }
    if(the(page, title(), is("Login Page")) { ... }

### See Also

You can create a [[polled|PolledExpressions]] _assertThat()_ or _the()_ expression
by inserting a [[timeframe]] into the expression.

