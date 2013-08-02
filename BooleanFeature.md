A _boolean feature_ is a feature that yields a boolean value.
That is, it implements `Feature<S,Boolean>`,
where S is the type of the subject.
See [[below|BooleanFeatures#an-example-of-a-boolean-feature]] for an example.

An expression that uses a boolean feature
can optionally omit the criteria:

    assertThat(button, is(visible());

Each expression method (tacitly) adds a silent matcher
equivalent to `is(true)`.
As a result, the example above is functionally equivalent to:

    assertThat(button, visible(), is(true));

In expressions like these,
the feature often reads exactly like a matcher.
See [[FeaturesVersusMatchers|Features versus Matchers]] for further information.

### An Example of a Boolean Feature

    public class Visible extends NamedFeature<WebElement,Boolean> {
        public Visible() {
            super("visible");
        }
     
        @Override
        public of(WebElement element) {
            return element.isPresent() && element.isVisible();
        }

        public static Visible visible() {
            return new Visible();
        }
    }


