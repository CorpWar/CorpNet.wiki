# Background information

There are two implementation at the moment. The first are a good old Client <-> Server implementation. Just set up a server and let the clients connect to it. The second is Peer-to-Peer implementation. At the moment the implementation are done so that every peer get connected to every other peer. This isn't always the default behavior wanted. I need to figure out how to use this. Below can you read how to use the two implementations. But in short. If you want a dedicated server you go with client <-> server and if you want the client to be both server and client you go with peer-to-peer instead. You can use both if needed.

There are some examples how to use this in the source test code. [Test exampels](https://github.com/CorpWar/CorpNet/tree/master/test/net/corpwar/lib/corpnet/chat).

## Client <-> Server

To get started with the server you need to create it. If no parameters are used the server will listen on 127.0.0.1 and on port 7854 with max 8 connections. Waiting queue are off as default. They are used if you want a server that can be full and people should wait in a queue to get in when other people are logging off.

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


## Peer-to-Peer