### How do I turn on logging?

```
passport.use(new OIDCStrategy({
    ...
    loggingLevel: 'info'    // <==== set loggingLevel to 'info', you will see the log in node console.
  }, function(...) {
  }
}
```