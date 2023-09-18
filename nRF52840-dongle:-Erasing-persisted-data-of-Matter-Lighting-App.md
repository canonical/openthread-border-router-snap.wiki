A factory reset of the dongle clears the storage (but not the flash memory). Once done, the Matter application is restarted and placed into BLE discovery mode.

To perform the factory reset
1. Start the application by opening a serial console

This can be done with Minisim

2. Press and hold the large white button (SW1 user programmable button)

Continue pressing for 3 seconds after seeing "Release button within 3000ms to cancel" in the logs.  
During this period, a blue LED will flash 4 times.

This is shown in the following video:


https://github.com/canonical/openthread-border-router-snap/assets/11150423/79dcc93b-cb2b-4b37-a9ef-abd461fc7a9d


Snippets of relevant logs displayed on the serial console:
```
...
[00:00:00.370,941] <inf> chip: [SVR]Fabric already commissioned. Disabling BLE advertisement
...
[00:32:53.126,739] <inf> app: Factory Reset Triggered. Release button within 3000ms to cancel.
...
[00:32:56.480,102] <inf> chip: [DL]Performing factory reset
[00:32:56.855,834] <inf> chip: [DL]Erasing Thread persistent info...
[00:00:12.625,488] <inf> app: Init CHIP stack
...
[00:00:01.172,149] <inf> chip: [DL]CHIP task running
[00:00:01.175,079] <inf> chip: [DL]CHIPoBLE advertising started
[00:00:01.176,849] <inf> chip: [DL]NFC Tag emulation started
```

Now, the device can be discovered over BLE:
```
$ bluetoothctl scan le | grep Matter
[NEW] Device CA:5E:86:D1:47:92 MatterLight
```