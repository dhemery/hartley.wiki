The Hartley expression methods
are designed
to read beautifully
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
toward the version that does the work.
There are two kinds of small steps:

 - Supply default components.
 - Consolide pieces of a fully specified condition
   into objects
   that do the work of evaluting the condition.

If the method you've called
_[[partially|FullyAndPartiallySpecifiedExpressions#partially-specified-expressions]]_
specifies the condition,
the method supplies one omitted component
and calls the version of the method
that takes that component.

### Example Small Step: Supplying a Default Satisfaction Criterion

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

### Example Small Step: Supplying a Default Polling Timeframe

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
