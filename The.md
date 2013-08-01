The `the()` method returns `true` or `false` to indicate whether a condition is satisfied.
It is useful primarily in `if` statements:

    if(the(button, is(visible()))) { ... }
    if(the(page, title(), is("Login Page"))) { ... }

### Polling

By default, the `the()` method evaluates the condition immediately.

You can insert a ticker into your expression
to poll until
either the condition is satisfied
or the ticker expires:

    if(the(button, eventually(), is(visible()))) { ... }
    if(the(page, title(), within(10, SECONDS), is("Login Page))) { ... }

If the condition is satisfied within the timeframe,
`the()` returns `true`.
If the ticker expires before the condition is satisfied,
`the()` returns `false`.

### Why Bother?

For many expressions,
the `the()` method offers little advantage over normal boolean expressions:

    if(button.isVisible()) { ... }
    if(page.title().equalTo("Login Page")) { ... }

There are three situations where `the()` is more useful than a plain boolean expression:

 * The subject has no single, expressively-named method to obtain the feature.
   The Hartley syntax allows you to _extend_ the subject
   beyond the language supplied by its interface.
   (See the next section.)
 * You want to poll for the condition.
   (See the previous section.)
 * The surrounding code uses Hartley-style expressions, and you want to match the style.
   (See your surrounding code.)

### Extending the Subject

#### A Troublesome Conditional

Suppose we are testing a web application using WebDriver.
We want to evaluate whether some HTML element is currently visible.
We could simply ask the element whether it is visible:

    WebElement element = ...;
    if(element.isVisible()) { ... }

There is a common situation in which this statement gives us trouble.
If the element is not currently present,
`isVisible()` throws an exception.

#### A Troublesome Solution

We could guard against the problem by adding another clause to our expression:

    if(element.isPresent() && element.isVisible()) { ... }

Because this situation is so common,
this solution would sprinkle this compound `&&` expression throughout our code.
Duplication.
Yuck.

#### A Better Solution

To solve the common problem without duplication,
I create a `Feature` object that encapsulates the compound feature.
Then I write a factory method named `visible()` that yields the compound feature.
Now I can use the factory method
(which yields a nice, safe test for visibility)
in conditional statements:

    if(the(button, is(visible()))) { ... }

#### Bonus!

Now that I have the compound feature object
and the nicely named factory method,
I can use it in all of my other expressions:

    assertThat(button, is(visible()));
    waitUntil(button, is(visible()));
    when(button, is(visible())).click();

### Hey Emery, why did you call it `the()`?

I struggled mightily with the name of this method.
Primarily I wanted a name that would read nicely:

 * In conditional statements such as `if` and `while`
 * In the context of a wide range of subjects, features, and criteria.

#### A Rejected Alternative

I considered `valueOf()`.
This reads nicely when the condition
is expressed as _subject, feature, criteria_:

    if(valueOf(page, title(), is("Login Page"))) { ... }

But it reads poorly
when the condition is expressed as _subject, boolean-feature_:

    if(valueOf(button, is(visible()))) { ... }

So far,
in the most of the hundreds of expressions where I want a boolean result,
`the()` reads perfectly.

#### One Drawback: Plural Subjects

The one drawback I've encountered is when the subject is plural:
Here is an awkward phrasing:

    if(the(documents, size(), is(3))) { ... }

If I rename the subject to make it singular, this reads better:

    if(the(documentSet, size(), is(3))) { ... }
