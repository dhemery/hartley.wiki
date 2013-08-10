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

> _[[assertThat(subject, feature, criteria)|AssertThat#assertthatsubject-feature-criteria]]_<br />
> _[[assertThat(subject, boolean-feature)|AssertThat#assertthatsubject-boolean-feature]]_

### assertThat(subject, feature, criteria)

### assertThat(subject, boolean-feature, criteria)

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

Polled assertions take two forms:

> _[[assertThat(subject, feature, timeframe, criteria)|AssertThat#assertthatsubject-feature-timeframe-criteria]]_<br />
> _[[assertThat(subject, timeframe, boolean-feature)|AssertThat#assertthatsubject-timeframe-boolean-feature]]_

Examples:

```java
assertThat(page, title(), eventually(), is("Login Page"));
assertThat(button, within(10, SECONDS), is(visible());
```