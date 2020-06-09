Low-Latency streaming works only when using [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode) or [USB streaming](https://github.com/exelix11/SysDVR/wiki/USB-streaming) modes.

By default SysDVR-Client will stream over RTSP to have a synchronized audio and video feed. It's possible to disable synchronization and caches to have a low-latency stream.

Due to software limitations it's not possible to stream the audio channel in real time, this means that low-latency streaming with audio (aka just audio or both channels) will have some delay, while just video can be almost real time.

### SysDVR-ClientGUI (Windows only)
First of all select the streaming source as you'd usually do according to your streaming mode ([USB](https://github.com/exelix11/SysDVR/wiki/USB-streaming) or [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode))

Then to stream in single channel mode select which channel you'd like to stream, choose the `Play in mpv` option which now should be unlocked, select the mpv path and click launch.

To stream both video and audio in low-latency mode select `Stream via RTSP (Recommended)`, select the mpv path and enable both `mpv low-latency mode (RTSP only)` and `mpv untimed (RTSP only)`, then click launch.

The `mpv untimed` option may create issues, if you notice something wrong try disabling it.

### SysDVR-Client
To stream in single channel mode append `--mpv <path to mpv executable>` at the end of the streaming command.\
This will automatically launch mpv by piping the data via stdin and as such only one stream is supported, by default it disables audio, specify `--no-video` to disable video instead.

Low-latency RTSP mode is purely a matter of configuring mpv, launch SysDVR-Client normally and add the following command line options to mpv: `--profile=low-latency --no-cache --cache-secs=0 --demuxer-readahead-secs=0 --cache-pause=no`, adding `--untimed` will disable synchronization to play the video feed as fast as possible but could break audio, `--no-correct-pts` will use fixed timesteps and seems to break audio.

Mpv docs about this can be found [here](https://mpv.io/manual/stable/#low-latency-playback)

You can also pipe SysDVR-Client stream output to any player using the `--stdout` option, this only supports one channel. Regular messages will be printed to the standard error.
