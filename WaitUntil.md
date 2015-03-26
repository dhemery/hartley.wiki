A _waitUntil()_ expression waits until its condition is satisfied.

Each form of _waitUntil()_ expression evalutes its condition repeatedly over some timeframe.

  - If the condition is satisfied within the timeframe,
    the method returns.
  - If the timeframe ends before the condition becomes satisfied,
    the method throws a `PollTimeoutException`
    describing the unsatisfied condition.

You may [[specify a timeframe|WaitUntil#specifying-the-timeframe]]:

> _waitUntil([[subject]], [[feature]], [[timeframe]], [[criteria]])_<br />
> _waitUntil([[subject]], [[timeframe]], [[boolean-feature|BooleanFeature]])_<br />

Or you may omit the timeframe,
in which case the expression uses the [[default timeframe|WaitUntil#default-timeframe]]:

> _waitUntil([[subject]], [[feature]], [[criteria]])_<br />
> _waitUntil([[subject]], [[boolean-feature|BooleanFeature]])_

### Specifying the Timeframe

You may specify the timeframe
over which _waitUntil()_ evaluates the condition:

> _waitUntil([[subject]], [[feature]], [[timeframe]], [[criteria]])_<br />
> _waitUntil([[subject]], [[timeframe]], [[boolean-feature|BooleanFeature]])_<br />

Examples:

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

### Default Timeframe

In the two most common forms of _waitUntil()_ expression,
you do not specify a timeframe:

> _waitUntil([[subject]], [[feature]], [[criteria]])_<br />
> _waitUntil([[subject]], [[boolean-feature|BooleanFeature]])_

With these forms,
_waitUntil()_ uses the [[default timeframe|WaitUntil#default-timeframe]].
It obtains the default timeframe
by calling the _[[eventually()|Eventually]]_ method,
which you implement.

Examples of _waitUntil()_ expressions
that use the default timeframe:
```java
waitUntil(button, is(visible()));
waitUntil(page, title(), is("Login Page"));
```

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
