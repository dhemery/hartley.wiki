A _polled_ expression repeatedly evaluates its condition
until either the condition is [[satisfied|PolledExpressions#satisfaction]]
or the [[poll timer expires|PolledExpressions#timeout]].

_[[waitUntil()|WaitUntil]]_ and _[[when()|When]]_ expressions
are always polled.

    waitUntil(page, is(loaded())); // Polls until satisfied or timeout
    when(page, is(loaded())).close(); // Polls until satisfied or timeout

By default,
_[[waitUntil()|WaitUntil]]_ and _[[when()|When]]_ expressions
use the [[default timeframe|Timeframe#default-timeframe]].

You may [[specify a timeframe|Timeframe#specifying-a-timeframe]]
for these expressions:

    waitUntil(page, within(10, SECONDS), is(loaded())); // Time out after 10 seconds
    when(page, within(3, SECONDS), is(loaded())).close(); // Time out after 10 seconds

_[[assertThat()|AssertThat]]_ and _[[the()|The]]_ expressions
are polled
only if they [[specify a timeframe|Timeframe#specifying-a-timeframe]].

    assertThat(page, is(loaded())); // Not polled
    assertThat(page, eventually(), is(loaded())); // Polled

### Satisfaction

If a condition is satisfied during a poll,
the result depends on the expression method:

  - _assertThat()_ returns, and execution continues with the subsequent statement.
  - _the()_ returns _true_.
  - _waitUntil()_ returns, and execution continues with the subsequent statement.
  - _when()_ either calls the supplied [[action]] or returns its [[subject]].

### Timeout

If the timeframe expires before the condition is satisfied,
the result depends on the expression method:

  - _the()_ returns _false_.
  - Each other expression method
    throws a `PollTimeoutException`
    that describes the unsatisfied condition.

### See Also

  - [[Timeframe]]
  - [[Waits versus polled assertions|UsageGuidelines#waits-versus-polled-assertions]]
