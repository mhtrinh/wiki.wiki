# Unlock OEM bootloader
* Settings > About Phone > Software Information > then tap on the Build Number for seven times to enable Developer options mode.
* Settings > Developer options 
   * OEM unlock
   * USB Debugging

# Odin
See https://github.com/mhtrinh/wiki/wiki/Flash-SM-T350-Galaxy-Tab-A-8.0-2015#install-odin

# Install TWRP  3.1.1

Download `twrp_3.1.1-1_sm-a320f_11917.tar` `no-verity-no-encrypt_ashyx.zip` and from https://forum.xda-developers.com/t/recovery-root-twrp-3-1-1-1-galaxy-a3-sm-a320f-fl-y-2017.3562302/

In Odin:
* Reboot into Odin mode Power + Vol Down + Home : Warning message. Wait there
* Plug USB + Start Odin
* In the Phone, press Volume Up to continue.  Wait for `<ID:0/008> Added!!` in Odin
* Options > Uncheck "Auto Reboot" in 
* Click on AP and select `twrp_3.1.1-1_sm-a320f_11917.tar` > Start
* Reboot with Power + Volume Down + Home
* Quickly switch to Power Volume Up + Home to go to TWRP mode
* Wipe > Format Data
* Install `no-verity-no-encrypt_ashyx.zip` : this will prevent Android from encrypting `/data` folder


Source: https://forum.xda-developers.com/t/recovery-root-twrp-3-1-1-1-galaxy-a3-sm-a320f-fl-y-2017.3562302/

# Install Sky Hawk Recovery 2.3
* Download `android_device_samsung_a3y17lte-SHRP.zip` from https://forum.xda-developers.com/t/unofficial-twrp-a320x-skyhawk-recovery-project-2-3.4107137/ 
* Copy to SD card on phone


