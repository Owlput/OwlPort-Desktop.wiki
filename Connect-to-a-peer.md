The most important thing for a peer to peer application is to establish connections to other peers.

## Find the address of the peer you want to connect to

### Listen on an address

In order to get the address of the remote peer, it needs to have an address to begin with. OwlPort doesn't automatically listen on any network interface on startup.   

In order to listen on an interface/address, navigate to `Conns > Listen`, type in the address you want to listen on, and click "Listen". The address should show up in the `Active Listeners` section. Click on the refresh button if it doesn't show up immediately. 

|      Address Type      |          Multiaddr Format         |
|:-----------------------|:----------------------------------|
| IPv4-TCP               | `/ip4/127.0.0.1/tcp/11111`        |
| IPv4-TCP(all addresses)| `/ip4/0.0.0.0/tcp/1111`           |
| IPv4-TCP(random port)  | `/ip4/127.0.0.1/tcp/0`            |
| IPv4-UDP(with QUIC)    | `/ip4/127.0.0.1/udp/11111/quic-v1`|
| IPv6-TCP(all addresses)| `/ip6/::/tcp/11111`               |

If it still doesn't show up, the address might be unavailable or malformed.   
If you want to remove a specific listener, click on the entry and click the "delete" button that pops up to remove it.  
Once you've listened on an address that is publicly reachable, tell your friends about your address and they should be able to connect to you.

### Peer discovery

What if I want to connect to random peers on the network? How can I learn their address without other means of communication? There is a dedicated page for peer discovery, please refer to it for more information about how we do peer discovery with `libp2p`.

### Relayed connection and hole-punching

If there is no publicly reachable address for your machine, don't worry, we have you covered with relayed connection. By connecting to a peer that is publicly visible by both peers and supports relay functionality, that peer will relay your data to your friends and vice versa. Don't worry about your privacy! All traffic sent through relayed connections is encrypted so that only the intended receiver can read your message, no one else.  
Please refer to its dedicated page for more information.

## Dial the address

Now you've got the address you want to connect to, navigate to `Conns > Dial`, paste your address in the input box and click "Dial". That's all. If the address is correct and reachable, you should be able to see the peer you intent to connect to in `Conns > Connected`. Click on the entry to learn about its capabilities, or click the plug button to disconnect.

