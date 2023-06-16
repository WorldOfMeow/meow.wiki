### Meow can be configured "Project-Wide" like this:
```java
Meow.setLengthFieldLength(8).enableLogging().disableLogging();
```
### Available methods:
```java
.setLengthFieldLength(8) // sets the length of the netty LengthFieldPretender (4 by default)
.enableLogging() // sets logging to Level.ALL
.disableLogging() // sets logging to Level.OFF
```