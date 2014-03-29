The Hartley expression methods
are named
so that they read beautifully
in test code.
They do not always read beautifully
(or even coherently)
outside that context.

Most Hartley methods
do their work
by calling other Hartley methods.
This fact,
combined with the fact that
the names make little sense outside their intended usage,
can make [the source code](https://github.com/dhemery/hartley/tree/master/src/main/java/com/dhemery/expressing)
difficult to understand at a glance.

Here are some hints
about the way
the source code is organized.

### One Expression Method Does All the Work

Conceptually,
each Hartley expression method
has one version
that does all the work.
In general,
this method
takes a [[Condition]] object,
evaluates it,
and responds appropriately
depending on whether the condition is satisfied.

### Other Methods Take Small Steps

Every other version
of the method
takes the parameters you've passed it
and takes one small step
toward the version that does the real work.
There are two kinds of small steps:

 - **A _supply_ step** supplies default values
   for one or more of the components
   that were not specified in the expression.  
 - **A _consolidate_ step**
   consolidates the components of a fully specified condition
   into objects
   that perform the evaluation.

### Supply Steps

Each expression method
that forms a
_[[partially-specified expression|FullyAndPartiallySpecifiedExpressions#partially-specified-expressions]]_
performs a _supply step_.

A supply step:

 1. Creates default values for one or more omitted components.
 1. Calls the version of the method
    that takes those components
    in addition to the ones that you supplied.

### Example Supply Step: Supplying a Default Satisfaction Criterion

Here is an example
of one method
supplying a default value
for an omitted satisfaction criterion.
Other methods work in a similar way.

This expression omits the `Matcher`
that supplies the satisfaction criteria:

```
assertThat(page, is(displayed()));
```

Here is the source code of this method:

```
public static <S> void assertThat(S subject, Feature<? super S,Boolean> feature) {
    assertThat(subject, feature, isQuietlyTrue());
}
```

The method takes a single small step:
It supplies a default satisfaction criterion
(`isQuietlyTrue()`)
and calls the version of `assertThat()`
that accepts the additional component (the matcher).

### Example Supply Step: Supplying a Default Polling Timeframe

Here is an example
of one method
supplying a default value
for an omitted timeframe.
Other methods work in a similar way.

This expression omits a timeframe for polling:

```
waitUntil(page, title(), is("Login Page"));
```

Here is the source code of this method:

```
public <S,V> void waitUntil(S subject, Feature<? super S, V> feature, Matcher<? super V> criteria) {
    waitUntil(subject, feature, eventually(), criteria);
}
```

The method takes a single small step:
It supplies a default timeframe for polling
(`eventually()`),
and calls the version of `waitUntil()`
that accepts the additional component.

### Consolidating Expression Components

Consider this expression:

```java
assertThat(page, title(), is("Login Page");
```

Now that we have an expression that _fully specifies_ its condition,
the work that remains is:

 1. Combine the subject and the feature
    into a _[[Sampler]]_
    (in particular: a _[[FeatureSampler]]_).
 1. Combine the sampler and the satisfaction criteria
    into a _[[Condition]]_
    (in particular: a _[[SamplerCondition]]_).
 1. Evaluate the condition (perhaps over time).
 1. Produce the result of the expression,
    depending on whether or not
    the condition was satisfied.

### Evaluating the Expression