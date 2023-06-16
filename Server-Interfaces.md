# MeowServerInterface
* The MeowServerInterface is a interface class with more or less the same features as the event consumers.
* The Interfaces are always first in the line of execution and have no built-in error handling.
* The interfaces execute in sorted order first to last.
### Create Example Server
```java
Meow.DataSerializer<String> stringSerializer = Templates.stringSerializer;        
Meow.Server<Meow.ServerClient<String>, String> server = new Meow.Server<>(stringSerializer, Meow.ServerClient::new);
```
## Create MeowServerInterface
```java
MeowServerInterface<String> meowServerInterface = new MeowServerInterface<>() {
    Meow.Server<Meow.ServerClient<String>, String> server; // Create a Instance for the Server if needed
    @Override
    public void onConnected(Meow.ServerClient<String> client) {
        System.out.println("Client connected!");
    }
    @Override
    public void onStop() {
        System.out.println("Server stopped!");
    }
    Override
    public void onReceived(Meow.ServerClient<String> client, String data, AtomicBoolean forward) {
        forward.set(false); // Interrupted the forwarding of the data to other listeners.
        client.send(data);
    }
    @Override
    public void onDisconnected(Meow.ServerClient<String> client) {
        System.out.println("Client disconnected!");
    }
    Override
    public void onException(Meow.ServerClient<String> client, Throwable e) {
        System.out.println("Exception occurred!");
    }
    Override
    public void onConfigured(ServerBootstrap bootstrap) {
        System.out.println("Server configured!");
    }
    Override
    public void onChannelInitialized(SocketChannel channel) {
        System.out.println("Client connecting...");
    }
    Override
    public void beforeStart(Meow.Server<Meow.ServerClient<String>, String> server) {
        this.server = server;
        System.out.println("Server is starting...");
    }
};
```
### Add the Interface
```java
server.addInterface(meowServerInterface);
```
### Test the Interface
```java
server.onReceived((client, data) -> {
System.out.println("Received data: " + data);
});
server.start(null, 800);
```