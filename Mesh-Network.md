ServerInterconnect supports a "plug 'n play" style mesh network configuration. In a ```Mesh```, there is no defined server as every connected entity is directly connected to every other entity. Data is sent to *everyone* not just to a server, therefore no information pertaining to an individual entity should be transmitted using this method. *An authenticated mesh network will be added shortly*

Mesh networks, by nature, can automatically be rebuilt quickly after a network failure, and since there is no defined host, entities can join and leave without consequence.

When creating a mesh network, you must give it a port and a list of IP addresses that are part of this mesh network.

```java
Mesh mesh = new Mesh(1337, "ip#1", "ip#2", "etc.");
```

Then initialize the mesh:

```java
mesh.initialize();
```

To send packets, call the ```broadcast()``` method:

```java
mesh.getManager().broadcast(new JsonMessagePacket("Hey guys! Its me!"));
```