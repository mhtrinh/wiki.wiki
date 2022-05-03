# What is wifi Mesh ?

![mesh](https://github.com/mhtrinh/wiki/blob/master/images/mesh.png)

Wifi mesh is basically replacing a switch with a wireless switch. You are replacing the cable with wifi link. There are different way on how to establish that wifi link, some proprietary, some open-source like 802.11s that Openwrt use.

For the wifi link, aka backbone, you can use 2.4Ghz or 5Ghz frequency. Parallel to the backbone, you have your normal wifi AP. Note: a wifi radio will only work at one channel at the time. Meaning that if your have a backbone on 2.4Ghz on channel 10, if you want a 2.4Ghz AP, it will run on channel 10. 
One way to minimize interference is to use backbone and normal AP at different band. Eg: 5Ghz backbone while normal wifi at 2.4Ghz


# In OpenWRT

Good guide: https://www.youtube.com/watch?v=vVoZppb_FR0

The node router are setup as "dumb AP": meaning that they only provide wifi, no DHCP, no firewall. 

The youtube video advice to use the node router in DHCP mode. This is problematic as if your mesh is not working, you cannot access to your node router even for fixing it !! As the node router cannot get an IP through the mesh so even if your connect to it by RJ45, you can't communicate with it as it don't have an IP. Just set a static IP on the node router, on the same subnet as the main router.


# Roaming

Once you have mesh running, you can activate Fast Roaming. This only useful if you really don't want internet cut when associating with another AP. Otherwise, setting 2 AP with the same SSID and password is totally fine without Roaming. 

The way client seems to behave:
* Scan for AP. 
* Choose one (some may order by signal strength ? Some may not ? ) that its know
* Associate with it. 
* If association get broken because signal is weak, then re do from the first step.
* Fast Roaming only help to associate with the new one faster as there are some pre-communication/agreement between the APs. So the new association process have less step.





 
