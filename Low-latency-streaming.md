Low-Latency streaming works only when using [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode) or [USB streaming](https://github.com/exelix11/SysDVR/wiki/USB-streaming) modes.

**Do not use these**, since version 5.0 SysDVR-Client will stream with its built-in player in low latency mode by default and it's much easier to setup.

The steps explained here are only for RTSP or [stdin interfaces](https://github.com/exelix11/SysDVR/wiki/Advanced-tips) to stream to other players.

# Video and audio low latency

### SysDVR-ClientGUI (Windows only)
First of all select the streaming source as you'd usually do according to your streaming mode ([USB](https://github.com/exelix11/SysDVR/wiki/USB-streaming) or [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode))

Enable the advanced options.

To stream both video and audio in low-latency mode select `Relay to a different video player via RTSP`, select the mpv path and enable both `mpv low-latency mode (RTSP only)` and `mpv untimed (RTSP only)`, then click launch.

The `mpv untimed` option may create issues, if you notice something wrong try disabling it.

### SysDVR-Client
Add `--rtsp` to the SysDVR-Client command line to relay the video data over RTSP rather than using the built-in player.

Low-latency RTSP mode is purely a matter of configuring mpv, launch mpv like this: `mpv rtsp://127.0.0.1:6666/ --profile=low-latency --no-cache --cache-secs=0 --demuxer-readahead-secs=0 --cache-pause=no`, adding `--untimed` will disable synchronization to play the video feed as fast as possible but could break audio, `--no-correct-pts` will use fixed timesteps and seems to break audio.

Mpv docs about this can be found [here](https://mpv.io/manual/stable/#low-latency-playback)

# Video very low latency
This mode transmits data to the video player directly skipping the RTSP packetization and your OS network stack, so it reduces latency to the minimum possible but as it uses the standard output for the process it can stream only one channel.

### SysDVR-ClientGUI (Windows only)
To stream in single channel mode select which channel you'd like to stream, enable advanced options ad and choose the `Play in mpv with low latency` option, select the mpv path and click launch.

### SysDVR-Client
To stream in single channel mode append `--mpv <path to mpv executable>` at the end of the streaming command.\
This will automatically launch mpv by piping the data via stdin, by default it disables audio, specify `--no-video` to disable video instead.


You can also pipe SysDVR-Client stream output to any player of choice using the `--stdout` option, this only supports one channel. Regular messages will be printed to the standard error.
