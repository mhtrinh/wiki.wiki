The aim is to whitelist certain domains and only allow DNS resolve on those domains

Here we use only `dnsmasq` and `iptables` !

## Requirement 
* Have a dedicated linux box that act as DNS server for the home network. 
* The home router have rule to direct all DNS request to dedicated linux box with `dnsmasq` running. That instance can be either a dumb DNS forwarder to your ISP DNS, or OpenDNS, or a Pi-hole like configuration

## How it work
* A second instance of `dnsmasq` run on a custom port, with whitelist domains.
* `iptables` will filter request coming from specific MAC and redirect to the second instance of `dnsmasq`

Turn on/off the restriction is a matter of enable/disable the `iptables` rule, which can be put in a script. Schedule it with `cron` or whatever scheduler that can run your script.

## Restricted dnsmasq config 
Create a dnsmasq config file `/path/restrictedDnsmasq.conf` : 
```
domain-needed
localise-queries
bogus-priv
no-resolv

interface=eth0
bind-interfaces
except-interface=lo

port=5353

log-queries
log-facility=/path/to/restrictedDnsmasq.log

local-ttl=300
log-async

# Whitelist website
# I am already running a dnsmasq so I just forward whitelist website to that instance
server=/google.com/192.168.1.20
server=/slack.com/192.168.1.20
server=/metservice.com/192.168.1.20

# Block the rest 
address=/#/127.0.0.1
```
Run the second instance with : `dnsmasq --keep-in-foreground --conf-file=/path/restrictedDnsmasq.conf`


## iptables rule
```
sudo iptables -t nat -A PREROUTING -p udp -i eth0 --dport 53 -m mac --mac-source MAC_TO_BE_RESTRICTED -j REDIRECT --to-port 5353
sudo iptables -t nat -A PREROUTING -p tcp -i eth0 --dport 53 -m mac --mac-source MAC_TO_BE_RESTRICTED -j REDIRECT --to-port 5353
```
To disable the rule:
```
sudo iptables -t nat -D PREROUTING -p udp -i eth0 --dport 53 -m mac --mac-source MAC_TO_BE_RESTRICTED -j REDIRECT --to-port 5353
sudo iptables -t nat -D PREROUTING -p tcp -i eth0 --dport 53 -m mac --mac-source MAC_TO_BE_RESTRICTED -j REDIRECT --to-port 5353
```

## More than one set of restriction
(not tested) You can create more instance of dnsmasq, each with its own set of whitelist and blacklist

Then setup `iptables` accordingly to map which device get what restriction by forwarding to the right instance 

## Pi-hole 
From v5.0, Pi-hole implement per-client blocking: https://docs.pi-hole.net/database/gravity/example/

From what I understand: to achieve this, pi-hole use it's own modified version of `dnsmasq` called `FTLDNS` : https://docs.pi-hole.net/ftldns/dns-resolver/

"Think of FTLDNS as dnsmasq with Pi-hole’s special sauce. This allows us to easily merge any upstream changes that get added, while still allowing us to continue to develop Pi-hole as we have been."

## Question comment
By any chance, if someone end up reading this page and have question, you can raise an issue ? 

