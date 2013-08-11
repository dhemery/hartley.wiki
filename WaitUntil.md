The _waitUntil()_ method evaluates its condition repeatedly over some timeframe.

  - If the condition is satisfied within the timeframe,
    the method returns.
  - If the timeframe ends before the condition becomes satisfied,
    the method throws a `PollTimeoutException`
    describing the unsatisfied condition.

There are four forms for _waitUntil()_.
In the first two forms,
you [[specify a timeframe|WaitUntil#specifying-the-timeframe]]
over which to evaluate the condition:

> _waitUntil([[subject]], [[feature]], [[timeframe]], [[criteria]])_<br />
> _waitUntil([[subject]], [[timeframe]], [[boolean-feature|BooleanFeature]])_<br />

In the next two forms,
you omit the timeframe,
and _waitUntil()_ uses the [[default timeframe|WaitUntil#default-timeframe]].

> _waitUntil([[subject]], [[feature]], [[criteria]])_<br />
> _waitUntil([[subject]], [[boolean-feature|BooleanFeature]])_


### Default Timeframe

If you do not specify a timeframe,
the _waitUntil()_ method uses the _[[default timeframe|Timeframe#default-timeframe]]_.
It obtains the default timeframe
by calling the _[[eventually()|Eventually]]_ method,
which you implement.

Examples of _waitUntil()_ expressions
that use the default timeframe:
```java
waitUntil(button, is(visible()));
waitUntil(page, title(), is("Login Page"));
```

### Specifying the Timeframe

You may specify the timeframe
over which _waitUntil()_ evaluates the condition:

```java
waitUntil(button, eventually(), is(visible()));
waitUntil(page, title(), within(10, SECONDS), is("Login Page"));
```

A [[timeframe]] is a [[ticker]] object
that knows how often to poll,
and how long to poll before expiring.

**Omit _eventually()_.**
Note that _waitUntil()_ uses the _[[eventually()|Eventually]]_ timeframe by default.
Therefore it is always unnecessary
to add _eventually()_ to a _waitUntil()_ expression.
In general,
omit _eventually()_ from _waitUntil()_ expressions.

**The _within()_ timeframe.**
Note that the Hartley library
does not currently supply a _within()_ method.
However,
it is easy to [[write your own|Within]].

### See Also

  - How the [[parts of an expression|ConditionSyntax]] relate to each other.
  - [[Timeframes|timeframe]] and the [[default timeframe|Timeframe#default-timeframe]].
  - How to write an _[[eventually()|Eventually]]_ method
    to supply the default timeframe.
  - How to write a _[[within()|Within]]_ method
    to supply custom timeframes.
  - The [[subtle differences|UsageGuidelines#waits-versus-polled-assertions]]
    between the _waitUntil()_ method
    and the polled forms of the _assertThat()_ method.
