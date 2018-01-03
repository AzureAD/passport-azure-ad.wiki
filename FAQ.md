### Trouble shooting

Please turn on the logging as follows. 

```
passport.use(new OIDCStrategy({
    ...
    loggingLevel: 'info'    // <==== set loggingLevel to 'info', you will see the logging messages in node console.
  }, function(...) {
  }
}
```

If authentication fails for any reason, look for "authentication failed due to:" in the logs, it will tell us the problem. 
