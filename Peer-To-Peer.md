## Peer-to-Peer

You need to have one peer started so other peers can connect to that one or to other peers. You need to know the ip and port on the peer to connect to it. If you need a central system to find peers you should use a master server, you can read about it [here](https://github.com/CorpWar/CorpNet/wiki/PeerToPeer-with-Master-Server).

You can create a peer either via an empty constructor or put in the port, ip and how many connection there can be.
If you use the empty constructor you get a random port number, let start to create a peer with a fixed ip and port.

```Java
  PeerToPeer peer = new PeerToPeer(20000, "127.0.0.1", 20);
  peer.startPeer();
```

Now we have a peer that listen on port 20000 and localhost.

To get messages we need to register a peer listener, we do that like this.

```Java
peer.registerPeerListerner(new PeerReceiverListener() {
  @Override
  public void connected(Connection connection) {
    // When another peer get connect to this you can collect information about that peer
  }
  @Override
  public void receivedMessage(Message message) {
    // When a peer send a message it gets here
  }
  @Override
  public void disconnected(UUID connectionId) {
    // When a peer get disconnected from this peer we get a notification
  }
});
```

Let take a look how another peer can connect to the first peer.
```Java
PeerToPeer peer = new PeerToPeer();
peer.startPeer();
peer.connectToPeer(20000, "127.0.0.1");
try {
  Connection connection = new Connection(InetAddress.getByName("127.0.0.1"), 20000);
  connection = peer.getPeers().get(connection.getConnectionId());
  
  // This one send a request to the peer that we want a list on all the peers that is connected
  connection.addToSendQue(SerializationUtils.getInstance().serialize(new RetrievePeerList()), NetworkSendType.PEER_DATA);
} catch (UnknownHostException e) {
  e.printStackTrace();
}
```

The first part just connect to the peer. The part in the try state we send a request to get a list of all the peers that is connected to the requested peer. You can collect the data in the receivedMessage method like this.
```Java
public void receivedMessage(Message message) {
  if (message.getNetworkSendType() == NetworkSendType.PEER_DATA) {
    Object object = SerializationUtils.getInstance().deserialize(message.getData());
    if (object instanceof PeerList) {
      PeerList peerList = (PeerList) object;
      for (PeerConnected peerConnected : peerList.peerConnected) {
        System.out.println(peerConnected.ipToPeer + ":" + peerConnected.peerPort + ":" + peerConnected.pingTime);
      }
    }
  }
}
```

This is the basic how to get a peer to peer connection going.