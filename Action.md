TBD

### The Future and Java 8

Java 8 includes new syntax and new library classes to support functional programming.
The Java 8 library defines `Consumer`,
an interface with intent similar to `Action`.

A future version of the Hartley library
will adapt its `Action` interface to extend `Consumer`.
The _when()_ expressions that currently take an action as their final parameter
will instead take a `Consumer`.

At that time,
Hartley _may_ deprecate its `Action` interface.
