# Introduction

Logging is done through SLF4J, and is used for debugging.

There are several debugging levels which filter the type of logs you see.

# Usage

Set logging preferences in `logging.properties`.

Add logging to a class:
``` Java
public class ExampleClass {
  private static final Logger logger = LoggerFactory.getLogger(ExampleClass.class);

  public ExampleClass () {
    // example of logging something
    logger.info("This is how you log something");
  }
}
```

See slf4j's [Logger](http://www.slf4j.org/apidocs/org/slf4j/Logger.html) for logging options.

