Low-Latency streaming works only when using [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode) or [USB streaming](https://github.com/exelix11/SysDVR/wiki/USB-streaming) modes.

By default SysDVR-Client will stream over RTSP to have a synchronized audio and video feed. It's possible to disable synchronization and caches to have a low-latency stream.

Due to software limitations it's not possible to stream the audio channel in real time, this means that low-latency streaming with audio (aka just audio or both channels) will have some delay, while just video can be almost real time.

# Video and audio low latency

### SysDVR-ClientGUI (Windows only)
First of all select the streaming source as you'd usually do according to your streaming mode ([USB](https://github.com/exelix11/SysDVR/wiki/USB-streaming) or [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode))

To stream both video and audio in low-latency mode select `Stream via RTSP (Recommended)`, select the mpv path and enable both `mpv low-latency mode (RTSP only)` and `mpv untimed (RTSP only)`, then click launch.

The `mpv untimed` option may create issues, if you notice something wrong try disabling it.

### SysDVR-Client
Low-latency RTSP mode is purely a matter of configuring mpv, launch SysDVR-Client normally and add the following command line options to mpv: `--profile=low-latency --no-cache --cache-secs=0 --demuxer-readahead-secs=0 --cache-pause=no`, adding `--untimed` will disable synchronization to play the video feed as fast as possible but could break audio, `--no-correct-pts` will use fixed timesteps and seems to break audio.

Mpv docs about this can be found [here](https://mpv.io/manual/stable/#low-latency-playback)

# Video very low latency
This mode transmits data to the video player directly skipping the RTSP packetization and your OS network stack, so it reduces latency to the minimum possible but as it uses the standard output for the process it can stream only one channel.

As said before, audio is delayed by switch OS, you can try this mode with audio but you won't get a completely real-time stream.

### SysDVR-ClientGUI (Windows only)
To stream in single channel mode select which channel you'd like to stream, choose the `Play in mpv` option which now should be unlocked, select the mpv path and click launch.

### SysDVR-Client
To stream in single channel mode append `--mpv <path to mpv executable>` at the end of the streaming command.\
This will automatically launch mpv by piping the data via stdin, by default it disables audio, specify `--no-video` to disable video instead.


You can also pipe SysDVR-Client stream output to any player of choice using the `--stdout` option, this only supports one channel. Regular messages will be printed to the standard error.
