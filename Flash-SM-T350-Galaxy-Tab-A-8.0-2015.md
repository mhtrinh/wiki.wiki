## Source 
Backlight issue: 
* https://forum.xda-developers.com/t/rom-sm-t350-unofficial-crdroidandroid-10-0-v6-17-android-10-galaxy-tab-a-8-0.4158163/page-3#post-83488241
* https://forum.xda-developers.com/t/unofficial-rom-lineageos-17-1-for-galaxy-tab-a-8-0-sm-t350.4162573/

## Get crAndroid v11
From : https://forum.xda-developers.com/t/rom-sm-t350-unofficial-crdroidandroid-11-0-v7-10-android-11-galaxy-tab-a-8-0.4293577/

## Get TWRP for Odin:
[TWRP_3.5.2_9_SM-T350_20210726_Unofficial.tar, from TWRP 3.5.2 SM-T350 ODIN DOWNLOAD](https://forum.xda-developers.com/t/rom-sm-t350-unofficial-crdroidandroid-11-0-v7-10-android-11-galaxy-tab-a-8-0.4293577/) 

## Install Samsung driver 
From: https://developer.samsung.com/android-usb-driver

## Install adb
From : https://developer.android.com/studio/releases/platform-tools

## Install odin
From: https://forum.xda-developers.com/t/patched-odin-3-13-1.3762572/

Get version `3.14.1_3B_PatcheB`

## Get gapps
From: https://opengapps.org/

Get version 11 for ARM (not 64)


## Check if the device have BOE panel
Tried using adb : the problem is to have adb with root permission. Seems not easy. So I just run tmux on the tablet and `su`. From there do a `cat /proc/cmdline`

The panel is: 
```
sched_enable_hmp=1 console=null androidboot.hardware=qcom user_debug=23 msm_rtb.filter=0x3F ehci-hcd.park=3 androidboot.bootdevice=7824900.sdhci androidboot.sec_atd.tty=/dev/ttyHSL0 loglevel=4 sec_log=0x100000@0xafe00008 sec_dbg=0x80000@0xaff00008 samsung.board_rev=4 androidboot.warranty_bit=1 androidboot.bootloader=T350XXU1AOJ1 lpm_levels.sleep_disabled=1 fg_reset=0 androidboot.boot_recovery=0 sec_debug.reset_reason=0x0 pmic_info=4 androidboot.debug_level=0x4f4c sec_debug.enable=0 sec_debug.enable_user=0 androidboot.cp_debug_level=0x55FF sec_debug.enable_cp_debug=0 vmalloc=340M cordon=a2c206b89ce700694b0eb5d70c59fc2f connie=SM-T350_OPEN_EUR_b1b92f9f497205748a09952be1b16152 androidboot.security_mode=1526595584 androidboot.emmc=true androidboot.serialno=d2701110077de725 androidboot.baseband=apq lcd_id=0x5d8810 mdss_mdp.panel=1:dsi:0:ss_dsi_panel_S6D7AA0_LSL080AL03_WXGA:1:none
```

## Get Marshmallow firmware
From [T350XXU1BPI2_T350XAR1BPI1_XAR.zip](https://forum.xda-developers.com/t/rom-sm-t350-unofficial-crdroidandroid-10-0-v6-17-android-10-galaxy-tab-a-8-0.4158163/page-3#post-83488241)


# Flash Marshmallow
* Boot tablet to Odin mode: restart and press Power + Vol Down + Home
* Start Odin on PC. Wait for `<ID:0/003> Added!!`
* Click on AP and select `T350XXU1BPI2_T350XAR1BPI1_HOME.tar.md5` file from `T350XXU1BPI2_T350XAR1BPI1_XAR.zip`
* Click "Start"
* Wait 20min and it will reboot several time.

# Flash TWRP
* Once it rebooted into Marshmallow (Settings > version)
* Reboot into Odin mode Power + Vol Down + Home
* In Odin, wait for  `<ID:0/003> Added!!`. 
* Click on AP and select `TWRP_3.5.2_9_SM-T350_20210726_Unofficial.tar` file from 

# Transfer files to device
* Boot the tablet normally
* Connect to PC and copy `open_gapps-arm-11.0-pico-20220215.zip` and `crDroidAndroid-11.0-20210919-gt58wifi-v7.10.zip`

# Backup with TWRP
* Boot into TWRP : Power Vol UP + Home
* Do a Backup

# Install crAndroid
* Boot to TWRP
* Wipe the System, Cache, Data and ART/Dalvik cache.
* Then "Install", select crDroid...zip then Flash
* Do the same to install GApps
* Wipe Davik cache again (not sure necessary)
* Reboot : take 10 min

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 


# Flash Magisk
Instruction from : https://topjohnwu.github.io/Magisk/install.html

I did not manage to follow the standard "Patch image" route because of Odin + crDroid ! 

Tried the TWRP route :
* Download Margisk v25.1 and rename the apk to .zip
* Boot into TWRP and install that .zip
* Boot normally and open Magisk : In the App section, click on Install

About the Patch image route:
* This device have ramdisk
* No vbmeta 
* `fastboot` is actually download mode / odin mode (Power + Vol DOWN + Home). There is no fastboot on Samsung device
