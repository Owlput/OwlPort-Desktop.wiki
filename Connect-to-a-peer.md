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

