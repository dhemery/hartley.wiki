The _assertThat()_ method evaluates a condition
and throws an exception if the condition is not satisfied.

The _assertThat()_ method
may be [[immediate|AssertThat#immediate-assertion]]
or [[polled|AssertThat#polled-assertions]].

### Immediate Assertions

An immediate assertion evaluates its condition
and throws an AssertionError exception
if the condition is not satisfied.
If the condition is satisfied,
_assertThat()_ returns
without throwing an exception.

Immediate assertions take two forms:

> _assertThat([[subject]], [[feature]], [[criteria]])_<br />
> _assertThat([[subject]], [[boolean-feature|BooleanFeature]])_

Examples:

```java
assertThat(page, title(), is("Login Page"));
assertThat(button, is(visible());
```

### Polled Assertions

A polled assertion evaluates its condition
repeatedly until either
the condition is satisfied
or the poll timer expires.
If the poll timer expires,
_assertThat()_ throws a PollTimeoutException.
If the condition is satisfied,
_assertThat()_ returns
without throwing an exception.

To write a polled assertion,
you insert a [[timeframe]] into the expression.
Polled assertions take two forms:

> _assertThat([[subject]], [[feature]], [[timeframe]], [[criteria]])_<br />
> _assertThat([[subject]], [[timeframe]], [[boolean-feature|BooleanFeature]])_

A [[timeframe]] is a [[ticker]] object
that knows how often to poll,
and how long to poll before expiring.

**The _eventually()_ timeframe.**
The Hartley library defines the  _[[eventually()|Eventually]]_ method
but does not implement it.
You must implement it yourself.
The main purpose of the _eventually()_ method
to supply the _[[default timeframe|Timeframe#default-timeframe]]_
for _[[wait()|Wait]]_ and _[[waitUntil()|WaitUntil()]]_ expressions,
but _eventually()_ is also useful in assertions.

**The _within()_ timeframe.**
Note that the Hartley library
does not currently supply a _within()_ method.
However,
it is easy to [[write your own|Within]].

Examples:

```java
assertThat(page, title(), eventually(), is("Login Page"));
assertThat(button, within(10, SECONDS), is(visible());
```

### See Also

  - [[Timeframes|timeframe]] and the [[default timeframe|Timeframe#default-timeframe]].
  - How to write an _[[eventually()|Eventually]]_ method
    to supply the default timeframe.
  - How to write a _[[within()|Within]]_ method
    to supply custom timeframes.
   - The [[subtle differences|UsageGuidelines#waits-versus-polled-assertions]]
    between the _waitUntil()_ method
    and the polled forms of the _assertThat()_ method.