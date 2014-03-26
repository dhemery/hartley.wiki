A _factory method_
is a method whose job
is to create an object.
Hartley expressions typically make extensive use of factory methods
to supply the expression's [[feature]] and its [[criteria]].

Consider this example:

```
waitUntil(page, title(), is(equalTo("Login Page")));
```

In this expression,
`title()` is a factory method.
It returns a [[Feature]] object
that knows how to retrieve a page's title.

And `equalTo()`
is a factory method
from the [[Hamcrest]] library.
It creates a [[Matcher]] object
that knows how to evaluate
whether one string is equal to another.
In this case,
it creates a [[Matcher]]
that evaluates whether a string
is equal to `"Login Page"`.