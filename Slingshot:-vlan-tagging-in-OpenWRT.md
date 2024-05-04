Slingshot require vlan tagging with vid 10. 

With OpenWRT 21.x :
```
cat /etc/config/network
[...]
config interface 'wan'
	option proto 'dhcp'
	option device 'eth1.10'

config switch
	option name 'switch0'
	option reset '1'
	option enable_vlan '1'

config switch_vlan
	option device 'switch0'
	option vlan '10'
	option vid '10'
	option ports '0t 5t'
```

See also: https://forum.openwrt.org/t/missing-wan-port-in-vlan-switch0-page-asus-rt-ac58u/58326/4