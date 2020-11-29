To use this mode you must [setup SysDVR-Client](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup), the USB driver is not needed.

In this mode SysDVR will send video and audio data to SysDVR-Client and it will relay both as an RTSP server.

There are two advantages with this approach, first you can choose to stream only one channel (so it will get more bandwidth) and second all the transmission overhead is handled by you pc so it does perform better, especially when the connection isn't excellent.

To use this mode select `TCP Bridge` mode in SysDVR Settings.

Now **launch a compatible game** and connect with the client in one of the following ways.

### SysDVR-ClientGUI (Windows only)
Select `TCP Bridge (network mode)`, type your switch IP address and click launch. In a few seconds the stream should start.

You can find your console IP address in the settings.

### SysDVR-Client
Launch it like: `SysDVR-Client bridge <switch ip address>`, replace `<switch ip address>` with your console IP address, no port is needed.

You can specify `--no-audio` and `--no-video` at the end to disable one of the streams.

If you don't like the built-in video player you can stream to a different one using one of the [external player options](https://github.com/exelix11/SysDVR/wiki/Advanced-tips#streaming-with-different-players).