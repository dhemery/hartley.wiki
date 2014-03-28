### Fully Specified Conditions

Every Hartley expression
specifies a condition.
A condition is _fully specified_
if the expression explicitly supplies
every component of the condition.

A fully specified condition
consists of three components:

 - The *[[subject]]* that the condition is about.
 - The *[[feature]]*
   of the subject
   that must satisfy the satisfaction criteria.
 - The *[[satisfaction criteria|Criteria]]*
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

 - The *[[subject]]*.
 - The *[[feature]]*.
 - The *[[satisfaction criteria|Criteria]]*.
 - The *[[timeframe]]* over which to evaluate the condition.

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

For example:

```
assertThat(page, is(displayed()));
```

In this example,
`is(displayed())` is a `boolean` feature.
The expression does not specify
the satisfaction criteria for this feature.
So the _[[assertThat()|AssertThat]]_ method
supplies the default criterion:
[[isQuietlyTrue()|IsQuietlyTrue]].

So this expression is equivalent to:

```
assertThat(page, is(displayed()), isQuietlyTrue());
```

#### Omitting the Timeframe

If your expression omits a timeframe,
the expression method supplies a default timeframe.

**Normally [[polled|PolledExpressions]] expressions.**
The _[[when()|When]]_
and _[[waitUntil()|WaitUntil]]_ methods
always poll the condition.
The default timeframe
for these methods is:
_[[eventually()|Eventually]]_.

So this expression:

```java
waitUntil(page, title(), is("Login Page"));
```

is equivalent to:

```java
waitUntil(page, title(), eventually(), is("Login Page"));
```

**Normally [[immediate|ImmediateExpressions]] expressions.**
If you do not specify a timeframe
for the _[[assertThat()|AssertThat]]_
and _[[the()|The]]_ methods,
the methods simply do their work
without polling.
You might say that
the default timeframe
for these methods is
_immediately._

