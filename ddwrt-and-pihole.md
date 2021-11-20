To make ddwrt redirect DNS request to a local dns server : 
* Services > Dnsmasq > Additional Dnsmasq Options : `dhcp-option=6,192.168.1.20`
   * You can use '#' to comment
* Setup > Basic Setup > Network Setup > Local DNS : 192.168.1.1 (the router IP). This improve DNS response somehow. Without it, I get random "temporary website not available"
* A reboot and some time (device dns cache may be ?) is required to apply

