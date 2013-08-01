### Returning the subject

    when(button, is(visible())).click();
    when(page, title(), is("Login Page")).close();

### Invoking an action

    when(button, is(visible()), click());
    when(loginPage, is(loaded()), submitCredentials(USERNAME, PASSWORD));

### Extending the Subject with Compound Actions

TBD

