**With SysDVR 5 it's recommended to stream with SysDVR-Client and then capture the screen with OBS for better performances. What is explained here should still work but it's not recommended**

Now that RTSP has been implemented you can just add SysDVR as a media source in OBS.

Launch RTSP streaming like you usually do, if you use SysDVR-ClientGUI don't select an mpv path when launching.

In OBS add a new media source and untick local file, then type `rtsp://<ip address>:6666/` and depeding on your streaming mode replace `<ip address>` with:
- `127.0.0.1` If you're using SysDVR-Client for [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode) or [USB streaming](https://github.com/exelix11/SysDVR/wiki/USB-streaming).
- Your console IP address if you're using [Simple network mode](https://github.com/exelix11/SysDVR/wiki/Network-RTSP-mode-(default-mode))

Low-latency mode is not supported for OBS