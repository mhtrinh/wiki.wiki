# Asus RT-AC58U
This router have a quirk that make VLAN configuration **non**-standard

Source: https://openwrt.org/toh/asus/rt-ac58u#specific_configuration

Basically, there are hardcoded vlan on the driver and that make LuCI interface incompatible: any change by the UI will break Internet/WAN port !!!

From `/etc/config/network`
```
config switch_vlan
	option device 'switch0'
	option vlan '1'
	option vid '2'
	option ports '0t 5'
```
The UI cannot generate `option ports '0t 5'`

Following the guide above to set a seperate vlan for each port and create a bridge device to group them together after

