To use this mode you must [setup SysDVR-Client](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup) and then the [USB driver](https://github.com/exelix11/SysDVR/wiki/USB-Driver).

To stream via USB select `USB` mode in SysDVR Settings on your console, then **launch a compatible game**.

Then launch Sysdvr-Client on your device and select `USB mode`, the console should appear in the list, select it to start streaming. 

On Windows if this is the first time you are using SysDVR you will need to install the driver or streaming will not work, you can do it from the `USB Driver` option in the main menu of the client.

You can also launch SysDVR-Client in a way that will automatically connect to your console, you can do this using one of the following methods:
- `SysDVR-Client.exe usb` : Will make the client automatically connect to the first console it detects
- `SysDVR-Client.exe usb --serial 123` : Will make the client connect to the first console it detects with with a serial number that ends with 123

You can check out the other options by running `SysDVR-Client.exe --help`