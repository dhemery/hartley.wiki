### Returning the subject

    when(button, is(visible())).click();
    when(page, title(), is("Login Page")).close();

### Invoking an action

    when(button, is(visible()), click());
    when(page, title(), is("Login Page"), close());
