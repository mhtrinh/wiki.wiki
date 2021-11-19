To make ddwrt redirect DNS request to a local dns server : 
* Services > Dnsmasq > Additional Dnsmasq Options : `dhcp-option=6,192.168.1.20`
* You can use '#' to comment
* A reboot and some time (device dns cache may be ?) is required to apply

