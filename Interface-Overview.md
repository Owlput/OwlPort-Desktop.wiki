# Overview
Currently the interface is divided into two parts:
 - A navigation bar on the left hand side(1),
 - A section that shows contents of the tab selected on the navigation bar(2).


![interface_overview](https://github.com/Owlput/OwlPort-Desktop/assets/59129019/82d73d7d-d7ce-4b91-82e8-207691669e64)

# Home

The home page is relatively empty right now, with a banner on top that shows the peer ID of this instance.  
You can select the text and copy the ID and paste later.

# Overview

This page shows overall status of your instance.  

## `Peers Connected` tab
This tab tells you how many peers this instance currently has direct connection to.  

OwlNest won't actively seeking for peers to connect unless told via kadelima(DHT) bootstrap functionality, or there is enough peers in the DHT by manually connecting peers with their addresses, more on its dedicated section. So this count would be 0 at startup.  

# Network
This tab is where things get interesting. Here you can tinker with your network topology.

## `mDNS` tab
mDNS, as the name suggests, is a DNS service, but only on your local network without a central DNS server. It will periodically send multicast query messages and wait for potential hosts to respond, then identify them.   

Here the mDNS functionality will only identify other OwlNest instances, or more specifically, other instances that is using `libp2p` as their networking stack and also using `libp2p` implementation of mDNS. More on how `libp2p` works with mDNS [here](https://github.com/libp2p/specs/blob/master/discovery/mdns.md).  

You can click into the tab to see peers that have been identified by mDNS. Note that OwlNest won't automatically connect to those peers, with the exception that the peer is added to local DHT and a DHT network walkthrough(aka bootstrapping) is being performed.  

You can press `ESC` on your keyboard to return to previous page.

## `Kad` tab

Kad is short for Kadelima. We won't get too deep into the technicals in this page so more on the algorithm [on Wikipedia](https://en.wikipedia.org/wiki/Kademlia). Basically, it's an address book that can be exchanged between peers.  

There are two modes:
 - Client: only listens on the network without publishing records on local instance.
 - Server: actively publish records on local instance while seeking for new records on other peers.

### `Peers` tab

You can browse the local address book here, and search for a specific peer with the search bar on top. Note that by pressing the button to the right of the search bar you will refresh to get the latest record.  
Once there are entries in the address book, you can click on it to show more of the record, including the address of the corresponding peer.  
You can copy the ID and/or its address by double-click on the text. Selection is not allowed.

### `Query` tab
You can issue a query that informs all peers participated in this DHT network to look for a specific peer with its peer ID. If the peer with the given peer ID is not found, its logically closest neighbors are returned.  