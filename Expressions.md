The Hartley library includes a domain specific language (DSL)
for evaluating boolean conditions,
and taking action depending on whether the conditions are satisfied.
I designed this DSL
to make it easy to express the kinds of evaluations
that I write over and over in test automation code.

 * [[Assert that|AssertThat]] a condition is satisfied
 * [[Evaluate whether|The]] a condition is satisfied
 * [[Wait until|WaitUntil]] a condition is satisfied
 * [[Take action when|When]] a condition is satisfied

Example expressions:

```java
assertThat(page, title(), eventually(), is("Login Page"));
if(the(page, title(), is("Login Page"))) { ... }
waitUntil(loginPage, is(loaded()));
when(loginPage, is(loaded())).submitCredentials(USERNAME, PASSWORD);
```

### Key Benefits

**More functionality with less code.**
Most of the time,
you can express a new condition
_without writing any new methods._
Given a set of [[Features|feature]]
for a class,
and a set of [[Matchers|matcher]],
you can simply combine them
to express many, many new conditions
_without writing additional methods_
on the class.

**Expressive.**
With a little bit of consideration,
you can write expressions
that fully and precisely
express their intentions in the code.

**Meaningful diagnostic information (almost) for free.**
When a Hartley assertion fails,
it automatically describes
_each [[component|ConditionSyntax]]_ of the expression.
Given a tiny bit of work
to make a component describe itself,
you get highly informative diagnostic messages
without additional cost.

Every time the Hartley polling mechanism
evaluates a condition
it can emit a diagnostic message
that fully and precisely
describes the condition.
When a condition is not satisfied,
the diagnostic message
can describe the reason for dissatisfaction.

**Take advantage of a large library of existing matchers.**
Hartley expressions use Hamcrest [[Matchers|Matcher]]
to express satisfaction criteria.
Hamcrest comes standard
with an extensive library of matchers.
You can use any of these matchers
in your code
without writing any new matcher code.

### Additional Details about the Syntax

**Parts of a condition.**
You express each condition
[[in terms of parts|ConditionSyntax]]:
[[subject]], [[feature]], and [[criteria]].
You can opitionally specify a [[timeframe]]
over which to evaluate the condition.

**Factory methods.**
You typically supply
the [[feature]], [[timeframe]], and [[criteria]]
(and sometimes the [[subject]])
by calling [[factory methods|FactoryMethods]]
whose names are specifically chosen
to make them read nicely in the expressions.

**Shorthand for boolean features.**
If [[the feature yields a boolean value|BooleanFeature]],
you may omit the criteria from the expression.

**Polled and immediate expressions.**
Each expression is either
an _[[immediate expression|ImmediateExpressions]]_
or a _[[polled expression|PolledExpressions]]._
A polled expression polls the condition
-- that is, it evaluates the condition repeatedly --
until either the condition is satisfied
or a timer expires.
An immediate expression evaluates the condition immediately,
without polling.

### See Also

  - [[Usage Guidelines|UsageGuidelines]]
  - [[How Expressions Work|HowExpressionsWork]]
  - [Hartley Expression Library Source Code](https://github.com/dhemery/hartley/tree/master/src/main/java/com/dhemery/expressing)
  - [[Reading the Source Code|ExpressionSourceCode]]