Peer discovery is key to any distributed network. 

## Kadelima(DHT)

[Kadelima](https://en.wikipedia.org/wiki/Kademlia) is a very powerful way for discovering peers with few(but not none) information about the network. Peers in the network that also support Kadelima will record information about peers they have or had connections to, and share the info with others. By querying for the information in a recursive way, we will gradually learn about the landscape of the entire network.  

### Bootstrapping

Kadelima cannot work without at least one known peer. The a few peers you know in advance are called bootstrap nodes.   
By connecting to bootstrap nodes and issue a query to them first, you will learn more about the network and ready for reaching out to more peers for more information.  

To start the bootstrapping process:
- navigate to `Network > Kad > Bootstrap`, 
- click on "Insert default nodes" to add bootstrap nodes to the network,
- click "Bootstrap" to start bootstrapping. 

You should see messages start to flow below the buttons, that's bootstrapping in action.  
If you do not see a lot of messages flowing through, please check your Internet connection.  
As bootstrapping continues, you will learn more and more peers on the network. Proceed to `Peers` to search for a specific peer. Click on an entry to see its listen address. Public addresses are colored in blue, local addresses in green.

## mDNS

[mDNS](https://en.wikipedia.org/wiki/Multicast_DNS) is a way of discovering hosts on the network using multicast messages, and thus require zero knowledge of the network. However, mDNS __only works on local network__ since multicast or broadcast messages do not propagate to the Internet.  

To see all the peers on your local network: 
- navigate to `Network > mDNS`.  

You will see all the peers discovered on your local network, and their listening addresses.   
Publicly reachable addresses are colored in blue and local addresses are in green.  
Click on the address will bring you directly to `Conns > Dial` page so that you can dial the address directly.

