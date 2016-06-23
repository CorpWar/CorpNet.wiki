# Background information

There are three ways to use this library, you can mix these types also.The first are a good old Client <-> Server implementation. Just set up a server and let the clients connect to it. The second is Peer-to-Peer implementation. You set up a peer and other can connect to that one or other peers as long as they know the ip and port. The third one is a PeerToPeer with a master server that can handle hole punching. Hole punching is used when peers are behind nat(own router) and need to find each other over internet without needing to port forwarding in there router. 

Below can you read how to use these three technics. But in short. If you want a dedicated server you go with client <-> server and if you want the client to be both server and client you go with peer-to-peer instead. You can use both if needed.

There are some examples how to use this in the source test code. [Test exampels](https://github.com/CorpWar/CorpNet/tree/master/test/net/corpwar/lib/corpnet/chat).

## Client <-> Server

To get started with the server you need to create it. If no parameters are used the server will listen on 127.0.0.1 and on port 7854 with max 8 connections. Waiting queue are off as default. They are used if you want a server that can be full and people should wait in a queue to get in when other people are logging off or get disconnected. Don't use local ip when you need connection from other computers.

```
Server server = new Server();
server.setPortAndIp(55433, "127.0.0.1"); // Listen to port 55433 and ip 127.0.0.1
server.setWaitingQue(true); // Use a listen queue
server.startServer(); // Start the server
```

To get the data from the server you need to register a listener that get all the data. You do it simple with this code

```
server.registerServerListerner(new DataReceivedListener() {
    @Override
    public void receivedMessage(Message message) {
        // message contain all you need when receiving some data
    }

    @Override
    public void disconnected(UUID connectionId) {
        System.out.println("Disconnected: " + connectionId.toString());
    }
});
```

You are now ready to receive connection to your server. Now we only need to setup the client to connect to this server. 

All we have to do to connect the client to the server are as follow
```
 Client client = new Client();
 client.setPortAndIp(55433, "127.0.0.1");
 client.startClient();
```
Just tell where the server are and start the thread on the client that handle all the connection to the server. After this is setup you can easily send messages to the server.

This code adds a listener to handle receiving data from the server
```
 client.registerClientListerner(new DataReceivedListener() {
      public void receivedMessage(Message message) {
       byte[] data = message.getData();
        ...
      }

      public void disconnected(UUID uuid) {
        // get notified if server get disconnected
        ...      
      }
  });
```

You can now send and receive reliable and unreliable data from both server and client.

### Send data

Client can only send reliable and unreliable data. It can not have a destination other than the server. So to send data from the client to the server you do it like this.

```
  client.sendReliableDataObject("Send a string object"); // Send a reliable object that will get to the server
  client.sendUnreliableDataObject("Send a string object"); // This message might get to the server
```

The server can do a lot more. It can ether send the same message to all the clients or target just one target to send to.
```
  server.sendReliableObjectToAllClients("Send a string object to all clients");
  server.sendUnreliableToAllClients("Send an unreliable object to all clients");
  server.sendReliableObjectToClient("Send a string objec to client", UUIDToAClient);
```

All of those calls can be done on byte level if you want to handle your own transformation.

## Peer-to-Peer

