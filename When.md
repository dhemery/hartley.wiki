A _when()_ expression
acts on its subject when its condition is satisfied.
Think of a _when()_ expression as establishing a precondition
before taking further action on the subject.

A _when()_ expression may [[return its subject|When#returning-the-subject]]
or [[perform a user-specified action on its subject|When#acting-on-the-subject]].

A _when()_ expression may [[specify a timeframe|When#specifying-the-timeframe]]
or [[use the default timeframe|When#default-timeframe]].

### Results

Each form of _when()_ expression evaluates its condition over some timeframe.

  - If the condition is satisfied within the timeframe,
    the method [[returns its subject|When#returning-the-subject]]
    or [[performs a user-specified action on its subject|When#acting-on-the-subject]],
    depending on the specific form of the expression.
  - If the timeframe ends before the condition becomes satisfied,
    the method throws a `PollTimeoutException`
    describing the unsatisfied condition.

### Returning the Subject

The most common form of _when()_
simply returns its subject.
This allows you to call a method on the subject:

> _when([[subject]], [[feature]], [[criteria]]).someMethod()_<br />
> _when([[subject]], [[boolean-feature|BooleanFeature]]).someMethod()_

For example:

```java
when(button, is(visible())).click();
when(page, title(), is("Login Page")).close();
```

The first example is equivalent to:

```java
waitUntil(button, is(visible()));
button.click();
```

and the second is equivalent to:

```java
waitUntil(page, title(), is("Login Page"));
page.close();
```

### Acting on the Subject

If you supply an [[action]],
the _when()_ method calls the action's _actOn()_ method,
passing it the subject:

> _when([[subject]], [[feature]], [[criteria]], [[action]])_<br />
> _when([[subject]], [[boolean-feature|BooleanFeature]], [[action]])_<br />

This is useful when you wish to invoke an action
that the subject's interface does not provide.
For example:

```java
when(button, is(visible()), flash());
when(page, title(), is("Login Page"), saveSourceTo(FILENAME));
```

This first example equivalent to:

```java
waitUntil(button, is(visible()));
flash().actOn(button);
```

and the second is equivalent to:

```java
waitUntil(page, title(), is("Login Page"));
saveSourceTo(FILENAME).actOn(page);
```

### Default Timeframe

If you do not specify a timeframe,
the _when()_ method uses the _[[default timeframe|Timeframe#default-timeframe]]_.
It obtains the default timeframe
by calling the _[[eventually()|Eventually]]_ method,
which you implement.

Examples of _when()_ expressions
that use the default timeframe:

```java
when(button, is(visible())).click();
when(page, title(), is("Login Page")).close();
when(button, is(visible()), flash());
when(page, title(), is("Login Page"), saveSourceTo(FILENAME));
```

### Specifying the Timeframe

You may specify the timeframe
over which _when()_ evaluates the condition:

```java
when(button, eventually(), is(visible())).click();
when(page, eventually(), title(), is("Login Page")).close();
when(button, within(10, SECONDS), is(visible()), flash());
when(page, title(), within(10, SECONDS), is("Login Page"), saveSourceTo(FILENAME));
```

A [[timeframe]] is a [[ticker]] object
that knows how often to poll,
and how long to poll before expiring.

**Omit _eventually()_.**
Note that _when()_ uses the _[[eventually()|Eventually]]_ timeframe by default.
Therefore it is always unnecessary
to add _eventually()_ to a _when()_ expression.
In general,
omit _eventually()_ from _when()_ expressions.

**The _within()_ timeframe.**
Note that the Hartley library
does not currently supply a _within()_ method.
However,
it is easy to [[write your own|Within]].

### See Also

  - How to create a custom [[action]].
  - How the [[parts of an expression|ConditionSyntax]] relate to each other.
  - [[Timeframes|timeframe]] and the [[default timeframe|Timeframe#default-timeframe]].
  - How to write an _[[eventually()|Eventually]]_ method
    to supply the default timeframe.
  - How to write a _[[within()|Within]]_ method
    to supply custom timeframes.
