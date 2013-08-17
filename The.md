A _the()_ expression evaluates whether its condition is satisfied.

It may evaluate its condition either
[[immediately|The#immediate-evaluation]] or [[over a specified timeframe|The#polled-evaluation]].

### Immediate Evaluation

An immediate _the()_ expression evaluates its condition immediately,
and returns _true_ or _false_
to indicate whether its condition is satisfied.

Immediate _the()_ expressions have two forms:

> _the([[subject]], [[feature]], [[criteria]])_<br />
> _the([[subject]], [[boolean-feature|BooleanFeature]])_

Examples:

```java
if(the(page, title(), is("Login Page"))) { ... }
if(the(button, is(visible()))) { ... }
```

### Polled Evaluation

A polled _the()_ expression evaluates its condition repeatedly over some timeframe.

  - If the condition is satisfied within the timeframe,
    the method returns _true_.
  - If the timeframe ends before the condition becomes satisfied,
    the method returns _false_.

The polled _the()_ method has two forms:

> _the([[subject]], [[feature]], [[timeframe]], [[criteria]])_<br />
> _the([[subject]], [[timeframe]], [[boolean-feature|BooleanFeature]])_

Examples:

```java
if(the(page, title(), within(10, SECONDS), is("Login Page"))) { ... }
if(the(button, eventually(), is(visible()))) { ... }
```

### Design Considerations

Of all the Hartley expressions,
the _the()_ expression is probably the most puzzling,
both [[in intent|The#the-intent]] and [[in name|The#the-name]].
Below I will do my best to explain.

#### The Intent

In many situations
_the()_ expressions offer little advantage over plain boolean expressions like these:

```java
if(button.isVisible()) { ... }
if(page.title().equals("Login Page")) { ... }
```

There are three situations where _the()_ is more useful than a plain boolean expression:

 * You want to [[poll the condition|The#polling]].
 * The subject has no single, expressively-named method to obtain the feature.
   The Hartley syntax allows you to [[extend the subject|The#extending-the-subject]]
   beyond the language supplied by its interface.
 * The surrounding code uses Hartley-style expressions, and you want to match the style.

#### Extending the Subject

**A Troublesome Conditional.**
Suppose you are testing a web application using WebDriver.
You want to evaluate whether some HTML element is currently visible.
You could simply ask the element whether it is visible:

```java
WebElement element = ...;
if(element.isVisible()) { ... }
```

There is a common situation in which this statement causes trouble.
If the element is not currently present,
_isVisible()_ throws an exception.

**A Troublesome Solution.**
You could guard against the problem by adding another clause to the expression:

```java
if(element.isPresent() && element.isVisible()) { ... }
```

Because this situation is so common,
this solution would sprinkle this compound _&&_ expression throughout your code.
Duplication.
Yuck.

**A Better Solution.**
To solve the common problem without duplication,
create a _[[Feature]]_ object that encapsulates the compound feature.
Then write a factory method named _visible()_ that yields the compound feature.
Now you can use the factory method
(which yields a nice, safe test for visibility)
in conditional statements:

```java
if(the(button, is(visible()))) { ... }
```

**Bonus!**
Now that you have a nicely named factory method
that yields the compound feature object,
you can use it in other expressions:

```java
assertThat(button, is(visible()));
waitUntil(button, is(visible()));
when(button, is(visible())).click();
```

#### The Name

Here is a reasonable question:
"Hey Emery, why on earth would you call a method _the()_?"

I struggled mightily with the name of this method.
Primarily I wanted a name that would read nicely:

 * In conditional statements such as _if_ and _while_
 * In the context of a wide range of subjects, features, and criteria.

**A rejected alternative.**
I considered _valueOf()_.
This reads nicely when the condition
is expressed as _subject, feature, criteria_:

```java
if(valueOf(page, title(), is("Login Page"))) { ... }
```

But it reads poorly
when the condition is expressed as _subject, boolean-feature_:

```java
if(valueOf(button, is(visible()))) { ... }
```

So far,
in most of the hundreds of expressions where I want a boolean result,
_the()_ reads perfectly.

**One drawback: Plural subjects.**
The one drawback I've encountered is when the subject is plural:
Here is an awkward phrasing:

```java
if(the(documents, size(), is(3))) { ... }
```

If I rename the subject to make it singular, this reads better:

```java
if(the(documentSet, size(), is(3))) { ... }
```

### See Also

  - How the [[parts of an expression|ConditionSyntax]] relate to each other.
  - [[Timeframes|timeframe]] and the [[default timeframe|Timeframe#default-timeframe]].
  - The _[[eventually()|Eventually]]_ timeframe
    and how to supply [[default tickers|DefaultTicker]].
  - How to write a _[[within()|Within]]_ method
    to supply custom timeframes.
