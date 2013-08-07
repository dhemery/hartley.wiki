An _immediate_ expression evaluates its condition immediately,
without [[polling|PolledExpressions]].

Of the four expression methods,
only _[[assertThat()|AssertThat]]_ and _[[the()|The]]_
have immediate forms.
Each of these expression methods
evaluates the condition immediately,
without polling:

    assertThat(button, is(visible());
    assertThat(page, title(), is("Login Page"));
    if(the(button, is(visible()))) { ... }
    if(the(page, title(), is("Login Page")) { ... }

### See Also

  - [[Polled Expressions|PolledExpressions]]
    shows how to create a _assertThat()_ or _the()_ expression
    by inserting a [[timeframe]] into the expression.

