## Source 
Backlight issue: 
* https://forum.xda-developers.com/t/rom-sm-t350-unofficial-crdroidandroid-10-0-v6-17-android-10-galaxy-tab-a-8-0.4158163/page-3#post-83488241
* https://forum.xda-developers.com/t/unofficial-rom-lineageos-17-1-for-galaxy-tab-a-8-0-sm-t350.4162573/

## Install Samsung driver 
From: https://developer.samsung.com/android-usb-driver

## Install adb
From : https://developer.android.com/studio/releases/platform-tools

## Install odin
From: https://forum.xda-developers.com/t/patched-odin-3-13-1.3762572/

Get version 3.14.2 patched

## Get gapps
From: https://opengapps.org/

Get version 11 for ARM (not 64)


## Check if the device have BOE panel
Tried using adb : the problem is to have adb with root permission. Seems not easy. So I just run tmux on the tablet and `su`. From there do a `cat /proc/cmdline`

The panel is: 
```
sched_enable_hmp=1 console=null androidboot.hardware=qcom user_debug=23 msm_rtb.filter=0x3F ehci-hcd.park=3 androidboot.bootdevice=7824900.sdhci androidboot.sec_atd.tty=/dev/ttyHSL0 loglevel=4 sec_log=0x100000@0xafe00008 sec_dbg=0x80000@0xaff00008 samsung.board_rev=4 androidboot.warranty_bit=1 androidboot.bootloader=T350XXU1AOJ1 lpm_levels.sleep_disabled=1 fg_reset=0 androidboot.boot_recovery=0 sec_debug.reset_reason=0x0 pmic_info=4 androidboot.debug_level=0x4f4c sec_debug.enable=0 sec_debug.enable_user=0 androidboot.cp_debug_level=0x55FF sec_debug.enable_cp_debug=0 vmalloc=340M cordon=a2c206b89ce700694b0eb5d70c59fc2f connie=SM-T350_OPEN_EUR_b1b92f9f497205748a09952be1b16152 androidboot.security_mode=1526595584 androidboot.emmc=true androidboot.serialno=d2701110077de725 androidboot.baseband=apq lcd_id=0x5d8810 mdss_mdp.panel=1:dsi:0:ss_dsi_panel_S6D7AA0_LSL080AL03_WXGA:1:none
```