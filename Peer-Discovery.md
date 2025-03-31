Peer discovery is key to any distributed network. 

## Kadelima(DHT)

[Kadelima](https://en.wikipedia.org/wiki/Kademlia) is a very powerful way for discovering peers with few(but not none) information about the network. Peers in the network that also support Kadelima will record information about peers they have or had connections to, and share the info with others. By querying for the information in a recursive way, we will learn about the entire network rather easily.

## mDNS

[mDNS](https://en.wikipedia.org/wiki/Multicast_DNS) is a way of discovering hosts on the network using multicast messages, and thus require zero knowledge of the network. However, mDNS __only works on local network__ since multicast or broadcast messages do not propagate to the Internet.

