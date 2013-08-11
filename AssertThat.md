An _assertThat()_ expression
asserts that its condition is satisfied.

An _assertThat()_ expression
may be [[immediate|AssertThat#immediate-assertion]]
or [[polled|AssertThat#polled-assertions]].

### Immediate Assertions

An immediate assertion
asserts that its condition is _currently_ satisfied.

  - If the condition is satisfied
    the method returns.
  - If the condition is not satisfied
    If the condition is not satisfied,
    the method throws an `AssertionError`
    that describes the unsatisfied condition.


Immediate assertions take two forms:

> _assertThat([[subject]], [[feature]], [[criteria]])_<br />
> _assertThat([[subject]], [[boolean-feature|BooleanFeature]])_

Examples:

```java
assertThat(page, title(), is("Login Page"));
assertThat(button, is(visible());
```

### Polled Assertions

A polled assertion evaluates its condition repeatedly over some timeframe.

  - If the condition is satisfied within the timeframe,
    the method returns.
  - If the timeframe ends before the condition becomes satisfied,
    the method throws a `PollTimeoutException`
    describing the unsatisfied condition.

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

A [[timeframe]] is a [[ticker]] object
that knows how often to poll,
and how long to poll before expiring.

**The _eventually()_ timeframe.**
The Hartley library defines the  _[[eventually()|Eventually]]_ method
but does not implement it.
You must implement it yourself.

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
