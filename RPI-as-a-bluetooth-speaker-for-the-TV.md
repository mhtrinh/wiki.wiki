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

## Setup bluetooth

