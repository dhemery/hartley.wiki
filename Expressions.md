The Hartley library includes an domain specific language (DSL) for evaluating boolean conditions, and taking action depending on whether the conditions are satisfied.
I designed this DSL to make it easy to express the kinds of evaluations
that I write over and over in test automation code.

 * [Asserting](AssertThat) that a condition is satisfied
 * [Evaluating](The) whether a condition is satisfied
 * [Waiting until](WaitUntil) a condition is satisfied
 * [Taking action when](When) a condition is satisfied

## Parts of a Condition

You specify the condition in several parts:

 1. A **subject**, an object about which the expression will make an evaluation.
 2. The particular **feature** of the subject to evaluate.
 3. The **criteria** of satisfaction.

For example:

    assertThat(page, title(), is("Login Page"));
    if(the(page, title(), is("Login Page"))) { ... }
    waitUntil(page, title(), is("Login Page"));
    when(page, title(), is("Login Page)).close();

For each expression:

 * The subject is _page_.
 * The feature being evaluated is the _title_ of the page.
 * The condition is satisfied if the title _is (equal to) "Login Page".

## Shorthand for Boolean Features

If the value of the feature is boolean,
you can omit the criteria:

    assertThat(button, is(visible());
    if(the(button, is(visible())) { ... }
    waitUntil(button, is(visible()));
    when(button, is(visible()).click();
