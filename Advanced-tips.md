## Hardware accelerated decoder
The built-in video player in SysDVR-Client 5.0 by default will use ffmpeg's default decoder for h264, in my tests this is always a software decoder, you can provide your own decoder name with the `--decoder <decoder name>` option from the command line.

This is especially useful on mini PCs where decoding the video stream in software is too slow. 

To view the decoders installed on your pc you can do `dotnet SysDVR-Client.dll --show-decoders`, in the output the decoder called `h264` is the default one, the part before `:` is the name you have to use with the `--decoder` option.

Note that the decoders shown are all the ones enabled in the ffmpeg build you're using, for example on an AMD pc you may see the Intel video decoder, that's not going to work.

As codecs are part of the ffmpeg libs you may want to provide your own libs, on windows replace the av*.dll files in `runtimes/win-x64/native` with your custom build. On linux and mac it depends on how you installed ffmpeg.

There's also the `--hw-acc` option that will choose the first decoder that it can find but it may not work because as explained earlier ffmpeg may show some decoders not compatible with your hardware.

## Streaming with different players
Since version 5.0 the client includes a built-in video player for best performances but it is still possible to stream to external players with following command line options:

- `--rtsp` will stream over rtsp on localhost on the port 6666, you can connect to it with players like mpv
- `--stdout` will stream the selected channel to the stdout, you can pipe this to other video players that support playing data from stdin. This is limited to one channel as it's not possible to launch two SysDVR-Client instances on the same console
- `--mpv` will stream the selected channel to mpv via stdin, automatically configuring its command line options

These can also be set by enabling the advanced options in SysDVR-Client GUI.

There are more command line options, you can see them by running `SysDVR-Client --help`

## Streaming setups
The best streaming setups i can think of, from best to worse, are: 
1) Switch and PC directly connected to each other via lan. For this to work you'd need to host a dhcp server, your own 90dns instance and a server to spoof conntest.
2) Switch and PC connected via lan to the same router.
3) Switch connected to a near 5GHz router and PC connected via lan.

## Streaming with OBS

**Since SysDVR 5 it's recommended to stream with SysDVR-Client and then capture the screen with OBS for better performances. What is explained here should still work but it's not recommended**

Now that RTSP has been implemented you can just add SysDVR as a media source in OBS.

Launch RTSP streaming like you usually do, if you use SysDVR-ClientGUI don't select an mpv path when launching.

In OBS add a new media source and untick local file, then type `rtsp://<ip address>:6666/` and depeding on your streaming mode replace `<ip address>` with:
- `127.0.0.1` If you're using SysDVR-Client for [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode) or [USB streaming](https://github.com/exelix11/SysDVR/wiki/USB-streaming).
- Your console IP address if you're using [Simple network mode](https://github.com/exelix11/SysDVR/wiki/Network-RTSP-mode-(default-mode))

## Multiple client instances over RTSP
You can stream multiple consoles to the same pc by launching SysDVR-Client multiple times, for RTSP you have to change the port by adding the `--rtsp-port <port number>` option to the command line. This is not supported in the GUI.