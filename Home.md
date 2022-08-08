Welcome to the SysDVR wiki, here you can find the new SysDVR guide.

Note that this guide is only for SysDVR verion 5.3.1, for previous versions refer to the [previous versions of the guide](https://github.com/exelix11/SysDVR/commits/master/readme.md) 

Before starting here's a few info to keep in mind:
- To use SysDVR your console must be hacked, as in be running a CFW
- Users reported that SysDVR doesn't seem to cause bans, either way I recommend not connecting to the internet at all while running a CFW
- Only games that support video recording (long press of the capture button) are compatible with SysDVR
    - There is an [experimental patch](https://github.com/exelix11/dvr-patches) to enable support for all games, use it at your own risk
- To stream homebrew you must launch a game that supports video recording with title takeover, aka keeping R pressed while launching the game will actually launch the homebrew launcher
- Stream quality depends heavily on the environment, you need a good usb wire or a stable connection
   - Stable connection means good WiFi signal strength on both pc and switch, NOT your internet speed

## Getting started
The first step is to [set up SysDVR on your console](https://github.com/exelix11/SysDVR/wiki/Setting-up-SysDVR).

Now you have to choose a streaming mode, currently there are three available:
- **TCP Bridge (recommended)**: Stream with max possible quality via network. 
   - [Setup SysDVR-Client on your pc](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup) (Only the first time)
   - Then follow the [TCP Bridge guide](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode)
- **USB**: Stream with max possible quality via USB, doesn't work when docked.
   - [Setup SysDVR-Client on your pc](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup) (Only the first time)
   - [Install the custom USB driver](https://github.com/exelix11/SysDVR/wiki/USB-Driver) (Only the first time)
   - Then follow the [USB streaming guide](https://github.com/exelix11/SysDVR/wiki/USB-streaming)
- **Simple network mode**: Stream with ok quality via network directly to a video player. This mode doesn't require the client app so you can stream to your phone or smart tv but it may have high latency or not look as good as the others. 
   - Follow the [simple network mode guide](https://github.com/exelix11/SysDVR/wiki/Network-RTSP-mode-(default-mode))

**In case of issues read the [troubleshooting page](https://github.com/exelix11/SysDVR/wiki/Troubleshooting)**

Is something missing in the guide ? You can find the old guide in the [readme history](https://github.com/exelix11/SysDVR/blob/9566c17b75716b68ea6a610b1006e4bcef3c0851/readme.md) and [wiki revisions](https://github.com/exelix11/SysDVR/wiki/Home/_history)