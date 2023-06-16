## Examples
Meow can be configured "Project-Wide" like this:
```java
Meow.setLengthFieldLength(8).enableLogging();
```
### Available methods
```java
.setLengthFieldLength() // sets the length of the netty LengthFieldPretender (4 by default)
.enableLogging() // sets logging to Level.ALL
.disableLogging() // sets logging to Level.OFF
```