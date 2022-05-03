
# Custom DNS vs DHCP option

`Custom DNS`: by default, the router use DNS server provide by the ISP, through DHCP on the WAN port. This option allow you to use a different DNS server of your choice.

DHCP option `6,dnsIp`: this `dnsIp` will be given to LAN client that are using DHCP in order to connect to the router. With, the client will use the dnsIP as their DNS server. Without this option, by default, the client will use the router IP as DNS server.

By default, the router use ISP DNS and client use the router as DNS

You can have both option and set on different DNS server

# Redirect DNS

You can implement a iptables rule that redirect all outgoing traffic on port 53 to your local DNS server. This only work if : 
* you have 2 subnets
* your client on one subnet
* your DNS server on a different subnet 

If you have all in one single subnet, you cannot redirect DNS queries, only block them. Your redirection will be rejected by the client. The reason : 
* clientIP querry DNS on 8.8.8.8
* router intercept and do a NAT (aka redirect) and change the packet destination from 8.8.8.8 to localDNS. The packet will have source=clientIP, dest=localDNS
* on localDNS, resolve the query and send the reply back to the packet source: clientIP. The packet will have source=localDNS, dest=clientIP
* the packet go to the router, skip the NAT as the packet source and dest are on the same subnet.
* on clientIP, it receive a packet from localDNS but it queried 8.8.8.8 so ignore that packet. 

Having a different subnet will force the packet to go through NAT in both direction. 

## Loophole
This redirect DNS still have loophole:
* Client can use a DNS server with different port than 53 
* DNS over HTTPS


## Issue with separate subnet
* DLNA and Chomecast will not work out of the box. Quite painful configuration in order to make these work.
* You cannot have different [[DNS server per client MAC trick|Parental-control-with-Dnsmasq-Whitelisting]]. As all packet arriving on localDNS have the correct sourceIP but source MAC will be  the router MAC address !
* Punching hole between subnet is a pain. If you allow everything in between then there is no point segregating the subnet, unless for DNS redirect. But then you have all those loophole that bypass the DNS redirection.

For this reason, I give up on having a separate subnet.


 