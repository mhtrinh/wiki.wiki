# Pulse audio cheatsheet

## List what go where :

   * `pacmd list-sink-inputs`
```
2 sink input(s) available.
    index: 46
        driver: <module-loopback.c>
        flags: VARIABLE_RATE START_CORKED
        state: RUNNING
        sink: 2 <alsa_output.usb-C-Media_Electronics_Inc._USB_Audio_Device-00.analog-stereo>
        volume: front-left: 66000 / 101% / 0.18 dB,   front-right: 66000 / 101% / 0.18 dB
                balance 0.00
        muted: no
        current latency: 126.82 ms
        requested latency: 27.55 ms
        sample spec: s16le 2ch 47989Hz
        channel map: front-left,front-right
                     Stereo
        resample method: speex-fixed-1
        module: 63
        properties:
                media.role = "music"
                module-stream-restore.id = "sink-input-by-media-role:music"
                media.name = "Loopback from PanasonicTV 55GX850_Series"
                media.icon_name = "audio-speakers-bluetooth"
    index: 47
        driver: <protocol-native.c>
        flags:
        state: RUNNING
        sink: 6 <bluez_sink.00_12_6F_6C_29_4D.a2dp_sink>
        volume: front-left: 66000 / 101% / 0.18 dB,   front-right: 66000 / 101% / 0.18 dB
                balance 0.00
        muted: no
        current latency: 250.02 ms
        requested latency: 45.32 ms
        sample spec: s24-32le 2ch 48000Hz
        channel map: front-left,front-right
                     Stereo
        resample method: speex-fixed-1
        module: 12
        client: 0 <Music Player Daemon>
        properties:
                media.name = "MPD pulse"
                application.name = "Music Player Daemon"
                native-protocol.peer = "UNIX socket client"
                native-protocol.version = "32"
                media.role = "music"
                application.icon_name = "mpd"
                application.process.id = "1135"
                application.process.user = "mhtrinh"
                application.process.host = "raspberrypi"
                application.process.binary = "mpd"
                application.language = "C"
                application.process.machine_id = "f7ca4285e73a44b9a08854ef9dfa1e34"
                module-stream-restore.id = "sink-input-by-media-role:music"
```
 
This show: 
   - `Loopback from PanasonicTV 55GX850_Series` (index 46) > `alsa_output.usb-C-Media_Electronics_Inc._USB_Audio_Device-00.analog-stereo` (sink 2)
   - `MPD pulse` (index 47) > `bluez_sink.00_12_6F_6C_29_4D.a2dp_sink` (sink 6)

To move the TV to bluetooth: `pacmd move-sink-input 46 6`

## Remove a virtual sink that you created
You need to use the module number: `pacmd list-sinks`
```
[...]
        channel map: front-left,front-right
                     Stereo
        used by: 0
        linked by: 0
        configured latency: 0.00 ms; range is 0.50 .. 2000.00 ms
        module: 26
        properties:
                device.master_device = "alsa_output.usb-C-Media_Electronics_Inc._USB_Audio_Device-00.analog-stereo"
                device.class = "filter"
                device.description = "Remapped usb"
                device.icon_name = "audio-card"
[...]
```

Here the sink have module `26`. To remove it: `pacmd unload-module 26`


## Rename a sink
Current trick: create a remap sink with a new name.
```
pacmd load-module module-remap-sink sink_name=NewName master=alsa_output.usb-C-Media_Electronics_Inc._USB_Audio_Device-00.analog-stereo remix=no
```

