### Trouble shooting

Please turn on the logging as follows. The logging message will tell you why authentication fails.

```
passport.use(new OIDCStrategy({
    ...
    loggingLevel: 'info'    // <==== set loggingLevel to 'info', you will see the logging messages in node console.
  }, function(...) {
  }
}
```