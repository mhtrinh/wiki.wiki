## Make MPD play into pulse
In `mpd.conf` add : 
```
audio_output {
        type            "pulse"
        name            "Stereo Pulse"
}
```

This will play to pulse default sink `pacmd list-sinks`, find the index that have an `*`

## Add a mono output to MPD and pulse
In `mpd.conf` add : 
```
audio_output {
        type            "pulse"
        name            "Pulse Mono"
        sink            "mono"
}
```

List sink in pulse and choose one: `pacmd list-sinks | grep name`

Create a mono sink: `pacmd load-module module-remap-sink sink_name=mono master=alsa_output.pci-0000_00_0e.0.analog-stereo channels=2 channel_map=mono,mono`

## Make MPD output to external card
List available sink : `pacmd list-sinks | grep name`
In `mpd.conf` add : 
```
audio_output {
        type            "pulse"
        name            "Pulse External"
        sink            "alsa_output.usb-C-Media_Electronics_Inc._USB_Audio_Device-00.analog-stereo"
}
```

To have a simpler name, use the remap trick that create a new sink with given name, and map it back to your original sink. See Pulse page

## MPD play audio to Pulse remotely (via LAN)
On mpd server:
`mpd.conf` :
```
audio_output {
        type    "pulse"
        name    "kitchen"
        sink    "kitchen"
}
```

`.config/pulse/default.pa` : 
```
load-module module-null-sink sink_name=kitchen
load-module module-rtp-send source=kitchen.monitor destination_ip=IP_REMOTE
```

On the remote pulse : 
`.config/pulse/default.pa`
```
.include /etc/pulse/default.pa
load-module module-combine-sink sink_name=both sink_properties=device.description=CombinedSink slaves=alsa_output.usb-C-Media_Electronics_Inc._USB_Audio_Device-00.analog-stereo,alsa_output.pci-0000_00_0e.0.analog-stereo
load-module module-rtp-recv sap_address=SRC_IP sink=both
```