## Creating a DataSerializer
This Serializer takes all incoming and outgoing data and converts them from and to a bytes array.
```java
Meow.DataSerializer<String> stringSerializer = new Meow.DataSerializer<>() {
    @Override
    public byte[] serialize(String data) {
        return data.getBytes(StandardCharsets.US_ASCII);
    }

    @Override
    public String deserialize(byte[] bytes) {
        return new String(bytes, StandardCharsets.US_ASCII);
    }

    @Override
    public Class<String> getType() {
        return String.class;
    }
};
```
## Creating a Server
```java
Meow.Server<Meow.ServerClient<String>, String> server 
        = new Meow.Server<>(stringSerializer, Meow.ServerClient::new);
```
### Example Server Ussage
```java
server.onReceived((client, data) -> client.send(data)); // Send all received data back to the client
server.start(null, 800); // Start the server to no bound address and port 800
```
## Creating a Client
```java
Meow.Client<String> client = new Meow.Client<>(stringSerializer);
```
### Example Client Ussage
```java
client.setAutoReconnect(true); // enable the auto-reconnect
client.beforeReconnect((allow) -> { // your own logic before reconnecting
    System.out.println("Reconnecting..."); // useful when you dont want the server to reconnect in a loop
    allow.set(true);
});

client.onConnected(() -> client.send("Hello Server!")); // send the server a message
client.onDisconnected(() -> System.out.println("Disconnected from server!")); // print the disconnect to console
client.onReceived(System.out::println); // print recieved data to console
client.connect("localhost", 800, 0); // connect the client to "localhost:800" with no timeout
```