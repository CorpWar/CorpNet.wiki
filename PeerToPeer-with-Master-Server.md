## Peer-To-Peer with Master Server

This setup require some more. You need a dedicated master server. The purpose of this server are just to register a peer that is behind a NAT and so other peers can ask the server where this registered peer are so they can connect to it. This technique are called hole punching and a lot of software use it.

To start the master server you need to do something like this.
```Java
public class MasterServerTest {

    public MasterServer() {
        MasterServer masterServer = new MasterServer("127.0.0.1", 44444, 100);
        masterServer.startMasterServer(false);
    }
    public static void main (String[] args)  {
        new MasterServer();
    }
}
```

This will create a master server that listen on port 44444 and can handle 100 connection.
To get a peer connected and exposing its ip and port you do like this.
```Java
PeerToPeer peerToMaster = new PeerToPeer();
peerToMaster.startPeer();
peerToMaster.connectToMasterServer("127.0.0.1", 44444);
peerToMaster.registerToMasterServer();
```

And to establish a connection to this peer from another via the master server you do it like this.
```Java
peerToMaster = new PeerToPeer();
peerToMaster.registerPeerListerner(this);
peerToMaster.startPeer();
peerToMaster.connectToMasterServer("127.0.0.1", 44444);
peers = peerToMaster.retrieveMasterServerList();
if (peers != null) {
  Peer peer = peers.peers.get(0);
  peerToMaster.connectToPeer(peer.externalPort, peer.externalIp);
  peerToMaster.connectToPeerViaMasterServer(peer.connectionID);
}
```

You can find the full source to this [here](https://github.com/CorpWar/CorpNet/tree/master/test/net/corpwar/lib/corpnet/masterserver)
It can be easier to follow it when you see the full code.