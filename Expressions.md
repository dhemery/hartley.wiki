The Hartley library includes an domain specific language (DSL) for evaluating boolean conditions, and taking action depending on whether the conditions are satisfied.
I designed this DSL to support common problems in test automation.

**Asserting that a condition is satisfied.**

> assertThat(subject, feature, criteria)

> assertThat(subject, boolean-feature)

**Evaluating whether a condition is satisfied.**

> the(subject, feature, criteria)

> the(subject, boolean-feature)

**Waiting until a condition is satisfied.**

> waitUntil(subject, feature, criteria)

> waitUntil(subject, boolean-feature)

**Taking action when a condition is satisfied**

> when(subject, feature, criteria).action()

> when(subject, boolean-feature).action()

> when(subject, feature, criteria, action)

> when(subject, boolean-feature, action)

**Specifying a timeframe for evaluating a condition**

> assertThat(subject, feature, timeframe, criteria)

> assertThat(subject, timeframe, boolean-feature)

> the(subject, feature, timeframe, criteria)

> the(subject, timeframe, boolean-feature)

> waitUntil(subject, feature, timeframe, criteria)

> waitUntil(subject, timeframe, boolean-feature)

> when(subject, feature, timeframe, criteria).action()

> when(subject, timeframe, boolean-feature).action()

> when(subject, feature, timeframe, criteria, action)

> when(subject, timeframe, boolean-feature, action)