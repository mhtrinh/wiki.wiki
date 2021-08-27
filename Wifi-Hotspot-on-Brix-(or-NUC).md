The brix (and nuc) have ethernet and wifi. It can be serve a second wifi hotpot to ease the weak internet router. 

# Requirement
* dnsmaq
* hostapd

# Make sure that NetworkManager is not managing the wlan. 
 Add this to `/etc/NetworkManager/NetworkManager.conf`:
```
[keyfile]
unmanaged-devices=interface-name:wlan*
```
* And restart 

I cannot find a way to exclude an interface from Suse's `wicked` network system. So currently need to switch to NetworkManager and exclude the wlan

# Setup dnsmasq
* Run a seperate instance of dnsmasq if needed. Config file as:
```
# Interface to bind to
interface=wlan3
except-interface=lo
bind-interfaces

localise-queries
domain-needed
bogus-priv 

# Specify starting_range,end_range,lease_time
dhcp-range=10.0.0.3,10.0.0.20,12h

server=192.168.1.20
```
* The error `dnsmasq: failed to create listening socket for 10.0.0.1: Address already in use`:
   * This is because another dnsmasq run on port 53.
   * Make sure `bind-interfaces` is in all `dnsmasq` config file and restart (not reload) the service !
* Run dnsmasq with `sudo dnsmasq --conf-file=wifiBrixDnsmasq.conf --keep-in-foreground`

# Open access
## Bridge approach
The problem arise when you add eth0 to the bridge interface, you loose the connection. As I understand: when adding eth0 to bridge, the eth0 become the slave and loose it IP. You need then assign IP to the bridge instead, but your connection already dropped ! 

Solution: run it in a script or at boot. 

But I am not familiar with how to force dhcpclient to run, especially behind NetworkManager. So current I use NAT approach

## NAT approach
```
#!/bin/bash
src=wlan3
dest=eth4

iptables -t nat -A POSTROUTING -o $dest -j MASQUERADE
iptables -A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -i $src -o $dest -j ACCEPT

# optional
sysctl -w net.ipv4.ip_forward=1
```
This give access to your whole network, all subnet ...


# Source
https://nims11.wordpress.com/2012/04/27/hostapd-the-linux-way-to-create-virtual-wifi-access-point/

https://wiki.archlinux.org/title/software_access_point
