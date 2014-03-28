### Fully Specified Conditions

Every Hartley expression
specifies a condition.
A condition is _fully specified_
if the expression explicitly supplies
every component of the condition.

A fully specified condition
consists of three components:

 - The *subject* that the condition is about.
 - The *feature*
   of the subject
   that must satisfy the satisfaction criteria.
 - The *satisfaction criteria*
   for the feature.

A fully specified condition
is satisfied if
_the feature
of the subject
satisfies the satisfaction criteria._

For example:

```
assertThat(page, title(), is("Login Page"));
```

The subject of this expression is `page`.

The specific feature evaluated by this expression
is the `title()` of the page.

The satisfaction criterion for this expression
is that the title compares equal to `"Login Page"`.

This condition is satisfied
if the page's title compares equal to `"Login Page"`.

### Fully Specified Expressions

In addition to a condition,
each expression specifies
a timeframe over which to evaluate the condition.
So a _fully specified expression_
explicitly provides four components:

 - The *subject*.
 - The *feature*.
 - The *satisfaction criteria*.
 - The *timeframe* over which to evaluate the condition.

A fully specified expression
is satisfied if
_the feature
of the subject
satisfies the satisfaction criteria
within the specified timeframe._


### Partially Specified Expressions

In some cases,
you can omit or more the components
of an expression.
The expression method
will supply default values
for the components that you omit.


#### Omitting the Satisfaction Criteria

If your expression
specifies a `boolean` feature
(a feature that yields a `boolean` value),
you may omit the satisfaction criteria.
The expression method
will supply a default criterion:
`isQuietlyTrue()`.
This matcher is similar to Hamcrest's `is(true)` matcher,
but `isQuietlyTrue()` always describes itself
with an empty string
so as not to inject noise into diagnostic messages.

For example:

```
assertThat(page, is(displayed()));
```

In this example,
`is(displayed())` is a `boolean` feature.
The expression does not specify
the satisfaction criteria for this feature.
So the `assertThat()` method
supplies the default criterion:
`isQuietlyTrue()`.

So this expression is equivalent to:

```
assertThat(page, is(displayed()), isQuietlyTrue());
```

#### Omitting the Timeframe

If your expression omits a timeframe,
the expression method supplies a default timeframe.

The [[When|`when()`]] and [[WaitUntil|`waitUntil()`]] methods
always poll the condition.
The default timeframe
for these methods is:
[[Eventually|`eventually()`]].

If you do not specify a timeframe,
The [[AssertThat|`assertThat()`]]
and [[The|`the()`]] methods
do not poll.
The default timeframe
for these methods is:
_immediately._
