The _when()_ method evaluates its condition repeatedly
until either the condition is satisfied
or the poll timer expires.
If the poll timer expires
_when()_ throws a PollTimeoutException.
If the condition is satisfied,
_when()_ either acts on its subject
(if the expression supplies an action)
or returns its subject.

There are eight forms of _when()_ expressions.
The first two forms
wait until the condition is satisfied,
then [[return the subject|When#returning-the-subject]].
You can then call some method on the subject.

> _when([[subject]], [[feature]], [[criteria]]).someMethod()_<br />
> _when([[subject]], [[boolean-feature|BooleanFeature]]).someMethod()_

The next two forms
wait until the condition is satisfied,
then [[act on the subject|When#acting-on-the-subject]]
by invoking an action that you supply:

> _when([[subject]], [[feature]], [[criteria]], [[action]])_<br />
> _when([[subject]], [[boolean-feature|BooleanFeature]], [[action]])_<br />

Each of the preceeding forms
uses the _[[default timeframe|When#default-timeframe]]_
to wait for the condition.
There are also four forms
in which you [[specify the timeframe|When#specifying-the-timeframe]]:

> _when([[subject]], [[feature]], [[timeframe]], [[criteria]]).someMethod()_<br />
> _when([[subject]], [[timeframe]], [[boolean-feature|BooleanFeature]]).someMethod()_<br />
> _when([[subject]], [[feature]], [[timeframe]], [[criteria]], [[action]])_<br />
> _when([[subject]], [[timeframe]], [[boolean-feature|BooleanFeature]], [[action]])_<br />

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

### Acting on the Subject

You may pass an [[action]] to the _when()_ method.
When the condition is satisfied,
the _when()_ method invokes the action's _actOn()_ method,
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

You implement the action that you wish to invoke.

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

  - How the [[parts of an expression|ConditionSyntax]] relate to each other.
  - [[Timeframes|timeframe]] and the [[default timeframe|Timeframe#default-timeframe]].
  - How to write an _[[eventually()|Eventually]]_ method
    to supply the default timeframe.
  - How to write a _[[within()|Within]]_ method
    to supply custom timeframes.
