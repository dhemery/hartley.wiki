### Waits Versus Polled Assertions

The _[[waitUntil()|WaitUntil]]_ method
and the polled version of the _[[assertThat()|AssertThat]]_ method
have identical effects:

    waitUntil(page, within(10, SECONDS), is(loaded()));
    assertThat(page, within(10, SECONDS), is(loaded()));

Each method polls its condition
until either it is satisfied or the poll timer expires.
If the condition is satisfied,
execution continues with the next statement in the code.
If the timer expires,
each method throws a `PollTimeoutException`.

The only difference between the two methods
is their names.

**Different names for different intentions.**
The names were chosen
so that each method expresses its _intention_ directly in the test code.  

The intention of a _waitUntil()_ expression
is to _wait for some condition to be satisfied_
before proceeding with the rest of the test.
There are many reasons you might do this.
For example,
you might wait for a page to become loaded
before you attempt to interact with the elements on the page.

The intention of an _assertThat()_ expression
is much stronger:
It _declares that the system under test
has the definite responsibility to satisfy the condition._

**To declare a responsibility.**
If your intention is to
_declare that the system under test
has the definite responsibility to satisfy the specified condition,_
use an _assertThat()_ expression.

**To wait for a condition.**
If your intention is to 
_wait for some precondition before proceeding with the test_,
use a _waitUntil()_ expression.

### Omit _eventually()_ in _waitUntil()_ and _when()_ Expressions

In _waitUntil()_ and _when()_ expressions,
_eventually()_ is unnecessary.

These two expressions are equivalent:

    waitUntil(page, is(loaded())); // Implicitly uses the default timeframe
    waitUntil(page, eventually(), is(loaded())); // Explicitly uses the default timeframe

As are these two:

    when(page, is(loaded())).close(); // Implicitly uses the default timeframe
    when(page, eventually(), is(loaded())).close(); // Explicitly uses the default timeframe

In general,
omit _eventually()_ in these expressions.

