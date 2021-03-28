## MPD run HTTP stream and remote play ffmpeg
MPD will run a continuous stream: ogg, mp3 or flac !

In `mpd.conf`:
```
audio_output {
        type            "httpd"
        name            "HTTP flac"
        encoder         "flac"
        port            "8001"
        format          "44100:16:2"
        compression     "8"
        mixer_type      "software"
}
```

On remote PC, where the speakers are connected to: run ffmpeg on the stream:
```bash
#!/bin/bash

url="http://MPD_SERVER_IP:8001"

while /bin/true;
do
    ffmpeg -i $url -f pulse -device alsa_output.pci-0000_00_0e.0.analog-stereo  "autoplay"
    sleep 0.5
done

```


## MPD play music through Pulse remotely
See Pulse and MPD

