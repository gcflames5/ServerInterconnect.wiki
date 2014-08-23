Creating a basic, unauthenticated server is very easy with serverinterconnect. Simply create a new instance of a ```ServerManager``` and initialize it.

A ```ServerManager``` takes a Socket and will automatically handle incoming connections for you.

If you don't care about your packets being encrypted, you can simply pass in a regular java ```ServerSocket``` and start your server:

```java
int port = 1337; //First, select the port that you want to listen o

ServerSocket socket = ServerSocket(port); //Next create a ServerSocket on that port

//Create a new Server Manager with the socket and start listening
TcpServerManager manager = new TcpServerManager(socket);
```

