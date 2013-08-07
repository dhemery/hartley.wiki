The _assertThat()_ method evaluates a condition
and throws an exception if the condition is not satisfied.

### Immediate Assertions

Immediate assertions take two forms:

> assertThat(subject, feature, criteria)<br />
> assertThat(subject, boolean-feature)

Examples:

    assertThat(page, title(), is("Login Page"));
    assertThat(button, is(visible());

At first blush,
the second form
(with the boolean feature as the second parameter)
looks an awful lot like a Hamcrest assertion.
[[The differences|FeaturesVersusMatchers]] are in the parameters
and in what happens inside the assertion method.


  - The second parameter to a Hamcrest assertion is a `Matcher`.
    A matcher's job is to quickly determine whether its subject
    satisfies the criteria.
    The intention with matchers
    is that for a given subject,
    a given matcher always returns the same answer.
  - The second parameter to a Hartley assertion is a boolean `Feature`.
    A feature's job is to _retrieve a value_ from (or about) its subject.
    The Hartley assertion quietly applies an `is(true)` matcher
    to the result retrieved by the feature.

    assertThat(subject, timeframe, boolean-feature);
    assertThat(subject, feature, timeframe, criteria);
