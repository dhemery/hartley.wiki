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

Examples:

```java
assertThat(page, title(), eventually(), is("Login Page"));
assertThat(button, within(10, SECONDS), is(visible());
```

### See Also

  - [[Timeframes|timeframe]] and the [[default timeframe|Timeframe#default-timeframe]].
  - The [[subtle differences|UsageGuidelines#waits-versus-polled-assertions]]
    between the _waitUntil()_ method
    and the polled forms of the _assertThat()_ method.