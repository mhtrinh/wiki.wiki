# Setup the rpi to act as a bluetooth speaker.
See also : 
* https://www.raspberrypi.org/forums/viewtopic.php?t=235519

## Setup pulseaudio
* Add you user to the `audio` group in order have access to alsa without beeing root: `usermod -a -G audio mhtrinh`
* Reboot because systemd may not take that in effect.

### Run pulseaudio as user instead of system wide

#### Auto start
* Systemd user service can only run where there is at least a login active (ssh or Xsession, but not tmux). To enable systemd user in headless setup : `loginctl enable-linger mhtrinh` <br/>
* Note: enable `KillUserProcesses` in `/etc/systemd/logind.conf` don't work. This setting seems to be only for X sessions.
* Start and enable the service : 
```
systemctl --user enable pulseaudio
systemctl --user start pulseaudio
```

#### config
* Copy `/etc/pulse/default.pa` to `~/.config/pulse/default.pa`
* Comment/disable `load-module module-suspend-on-idle`

#### Debug pulseaudio
* Kill the service and run in terminal `pulseaudio -vvvv`
* `pactl` Used to control a running PulseAudio sound server.
* `pacmd` Used to reconfigure a PulseAudio sound server during runtime.

#### Pulse volume 
* Once you have mpd and bluetooth connected, you can then change the volume on the rpi side among the sink-inputs:
```
pactl list sink-inputs 
Sink Input #40
        Driver: module-loopback.c
        Owner Module: 39
        Client: n/a
        Sink: 2
        Sample Specification: s16le 2ch 48140Hz
        Channel Map: front-left,front-right
        Format: pcm, format.sample_format = "\"s16le\""  format.rate = "48000"  format.channels = "2"  format.channel_map = "\"front-left,front-right\""
        Corked: no
        Mute: no
        Volume: front-left: 66000 / 101% / 0.18 dB,   front-right: 66000 / 101% / 0.18 dB
                balance 0.00
        Buffer Latency: 136808 usec
        Sink Latency: 20833 usec
        Resample method: speex-fixed-1
        Properties:
                media.role = "music"
                module-stream-restore.id = "sink-input-by-media-role:music"
                media.name = "Loopback from PanasonicTV 55GX850_Series"
                media.icon_name = "audio-speakers-bluetooth"
```
* Changing the volume with : `pactl set-sink-input-volume 40 6600`
* Pulse seems to not remember sink-input volume even if you have set `flat-volumes`. When reconnect, they get a new sink-input id, and use the highest sink-input volume in use or the last one that have been disconnected. May be because it remember only per module or driver ? Lucky us, mpd have it own volume setting (when setup correctly). 

## Setup bluetooth
* Declare the bt capability with : `Class = 0x41C` in `/etc/bluetooth/main.conf`
* First time: pair with the TV : `bluetoothctl`
```
[bluetooth]# list
Controller 00:1A:7D:DA:71:13 raspberrypi #1 [default]
Controller 00:1A:7D:DA:71:AD raspberrypi 
[bluetooth]# select 00:1A:7D:DA:71:AD
[bluetooth]# list
Controller 00:1A:7D:DA:71:13 raspberrypi #1 
Controller 00:1A:7D:DA:71:AD raspberrypi [default]
[bluetooth]# system-alias audioBridge
Changing audioBridge succeeded
[CHG] Controller 00:1A:7D:DA:71:AD Alias: audioBridge
[bluetooth]# discoverable on
Changing discoverable on succeeded
[CHG] Controller XX:XX:XX:XX:XX:XX Discoverable: yes
[bluetooth]# pairable on
Changing pairable on succeeded
[bluetooth]# agent on
Agent registered
```
   * In the TV, go in Setup > Bluetooth > Pair . Acceptance and MAC should show up in `bluetoothctl`
```
[bluetooth]# trust YY:YY:YY:YY:YY:YY
[bluetooth]# quit
```
* Once pair, it should remember over reboot. `agent` is only needed for pairing. You need an agent running as service if you want to have rpi to pair with anyone requesting it (your neighbour ??)
* Note: RPi onboard bt is crap ! Unusable sound. Use external one !

### Autoconnect to the TV
* Below are just for historic reference. Use DBus (in python, use pydbus) to connect to a device. It's much more reliable than using bluetoothcl in scripting !!
* Note: it seems that the adapter need to be discoverable in order for it to connect a device

#### bluetoothcl scripting
* This is unreliable. Probably only work with one bluetooth adapter.
* The TV when turn on, actually wait for the connection (passive). To make the rpi establish the connection: `echo -e "connect YY:YY:YY:YY:YY:YY" | bluetoothctl 2>&1 > /dev/null`
* Check for connection : `hcitool con | grep MAC`
   * Wait for 10s before running the check because when it try to connect, the connection will show up in `hcitool con`
   * TODO: better way to detect established connection

#### Trigger the connection script with IR : 
* `irexec` is a service that read from lircd socket and run command
* Commands are stup in `/etc/lirc/irexec.lircrc` with it's own format. 
* I use the TV_POWER button to trigger the bt connect to the TV as the later is passively waiting for bt connection..
* Tried to use python script but it get disconnectd by lircd after awhile for some reason ...



## Issue encounter
### Run script on connect using udev:
* For some reason, my systemd-udev ran before the switch rootfs happen. As consequence: udev see `/` as read-only. When you run your script it won't log to anywhere unless it's on `/dev/shm` <br />
* Symptom : nothing happen, your script don't like to be run. Restart systemd-udev and everything works !.
* Currently I just don't use udev. Just run the script after the connection script.
* For future reference : 
```
cat /etc/udev/rules.d/50-connectTv.rules 
ACTION=="add", SUBSYSTEM=="input", ATTR{name}=="C8:B4:22:43:DB:6A", RUN+="/bin/bash -x /home/mhtrinh/iot/btTV/onConnectTv.sh"
```

### MPD Volume
* MPD always start playing at 100% (very loud) volume
* Try to set `flat-volumes` to `no` in `~/.config/pulse/daemon.conf` but nothing change
* Turn out that I edit the wrong pulse conf file and by defaul mpd ulse `hardware` mixing, which take the volume from pulse, which is at 100% (see pulse volume)
* Solved by putting `mixer_type      "software"` in the right mpd conf file

