TBD

### The Future and Java 8

Java 8 includes new syntax and new library classes to support functional programming.
The Java 8 library defines `Predicate`,
an interface with intent similar to `Matcher`.

A future version of the Hartley library
_may_ add expressions that take
predicates as criteria.

If the Hamcrest library
adapts `Matcher` to `Predicate`,
the Hartley library _may_ deprecate its direct use of `Matcher`.

Matchers have an important feature
that predicates do not:
The ability to describe a mismatch.
The Hartley library uses this feature
when it throws assertion exceptions
and poll timeout exceptions.
The diagnostic value of this "mismatch description"
is so important
that I will make sure to retain the ability
in any future version of the Hartley library.

And I will likely allow `Predicate` objects
in the _criteria_ slot
only if I can find a way
to require predicates to describe mismatches.
