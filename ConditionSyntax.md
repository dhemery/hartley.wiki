You specify each condition in several parts:

 1. The **[[subject]]** about which the expression will make an evaluation.
 2. The particular **[[feature]]** of the subject to evaluate.
 3. The **[[criteria]]** of satisfaction.
 4. An optional **[[timeframe]]** over which to evaluate the condition.

For example, in the expression:

    assertThat(page, title(), eventually(), is("Login Page"));

These are the parts:

  - The subject is _page_.
  - The feature being evaluated is the _title_ of the page.
  - The timeframe is _eventually_ (a default timeframe established by your code).
  - The condition is satisfied if the title _is (equal to) "Login Page"_ within the default timeframe.

### The Possible Forms

You may express a condition in any of these forms:

> subject feature criteria<br />
> subject boolean-feature<br />
> subject feature timeframe criteria<br />
> subject timeframe boolean-feature

One way to think about this is:

  - The subject always comes first.
  - The criteria always come last.
  - You can think of a boolean feature as a kind of criterion.
  - The timeframe always goes next to last.
