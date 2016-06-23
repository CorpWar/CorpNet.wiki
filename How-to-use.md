# Background information

There are three ways to use this library, you can mix these types also.The first are a good old Client <-> Server implementation. Just set up a server and let the clients connect to it. The second is Peer-to-Peer implementation. You set up a peer and other can connect to that one or other peers as long as they know the ip and port. The third one is a PeerToPeer with a master server that can handle hole punching. Hole punching is used when peers are behind nat(own router) and need to find each other over internet without needing to port forwarding in there router. 

Below can you read how to use these three technics. But in short. If you want a dedicated server you go with client <-> server and if you want the client to be both server and client you go with peer-to-peer instead. You can use both if needed.

There are some examples how to use this in the source test code. [Test exampels](https://github.com/CorpWar/CorpNet/tree/master/test/net/corpwar/lib/corpnet/chat).


- [Client <-> Server](https://github.com/CorpWar/CorpNet/wiki/Client-Server)
- [PeerToPeer](https://github.com/CorpWar/CorpNet/wiki/Peer-To-Peer)
- [PeerToPeer with Master Server](https://github.com/CorpWar/CorpNet/wiki/PeerToPeer-with-Master-Server)
