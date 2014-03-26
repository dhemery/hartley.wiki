Every Hartley expression evaluates
whether some Java object
is in some condition.
The first parameter to any Hartley expression method
is the _subject_ of the expression.
It is a Java object
that may or may not
be in the condition described by the expression.

Any Java value may be the subject of a Hartley expression.
Typically the subject of an expression
is a Java object.

For example,
the subject of each of these expressions is `page`:

```
assertThat(page, title(), is("Login Page");
if(the(page, title(), is("Login Page"))) { ... }
waitUntil(page, title(), is("Login Page"));
when(page, title(), is("Login Page")).close();
```

In each case,
the expression evaluates
whether the page's title is (equal to) `"Login Page"`.