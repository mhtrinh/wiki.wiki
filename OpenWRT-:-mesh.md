# Custom DNS vs DHCP option

`Custom DNS`: by default, the router use DNS server provide by the ISP, through DHCP on the WAN port. This allow you to force a DNS server of your choice that will be used by the router itself.
DHCP option `6,dnsIp`: this dnsIp will be given to LAN client that are using DHCP in order to connect to the router. With, the client will use the dnsIP as their DNS server. Without this option, by default, the client will use the router IP as DNS server.

By default, without

 
