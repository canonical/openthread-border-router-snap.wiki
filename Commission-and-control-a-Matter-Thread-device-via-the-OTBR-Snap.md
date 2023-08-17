## Setup the environment
- Ubuntu Desktop 23.04

- nRF52840 dongle (A) with RCP firmware as an RCP

- nRF52840 dongle (B) with the Thread lighting app running on it.
Flashing and running the Thread lighting app on the device is beyond the scope of this guide. 
Please refer to [here](https://github.com/project-chip/connectedhomeip/tree/master/examples/lighting-app/nrfconnect). 

## Install and configure the OTBR snap
1. [Build, install, and configure the snap](https://github.com/canonical/openthread-border-router-snap#snap-build-and-installation)

2. Connect the RCP dongle (A) to a USB port

3. Start the OTBR snap:
```bash
snap start openthread-border-router
```

Follow the logs with `snap logs -f openthread-border-router`.

## Form a Thread network

Use the CTL tool to initialize the Thread network:
```bash
sudo openthread-border-router.ot-ctl
> dataset init new
Done
> dataset commit active
Done
> ifconfig up
Done
> thread start
Done
```
Those can be chained together in a single command: 
```
sudo openthread-border-router.ot-ctl dataset init new && \
sudo openthread-border-router.ot-ctl dataset commit active && \
sudo openthread-border-router.ot-ctl ifconfig up && \
sudo openthread-border-router.ot-ctl thread start
```

Alternatively, these steps could be performed with the GUI at [https://localhost](https://localhost). 
Please refer to the instructions [here](https://openthread.io/guides/border-router/web-gui.md) to configure and form, join, or check the status of a Thread network using the GUI.

## Pair the Thread lighting device
1. Make sure that the Thread lighting app is running on dongle (B) and the device is in BLE advertisement mode

2. Obtain the OTBR operational dataset (OTBR network's credentials):
```bash
$ sudo openthread-border-router.ot-ctl dataset active -x
0e080000000000010000000300001935060004001fffe00208cc7d9beecee8f6130708fdc0ab47f9451616051026ea0f49b3fbf3b7c21dbfbc57797cd9030f4f70656e5468726561642d666561360102fea604102f598bd256e2400f88c7695d025fce340c0402a0f7f8
Done
```
The printed hex number is the Thread network credential operational dataset. We need this later for the pairing via Chip Tool.

3. Install and configure the [Chip Tool snap](https://snapcraft.io/chip-tool)

4. Pair the Thread device over Bluetooth LE
```bash
sudo chip-tool pairing ble-thread 110 hex:<0e08...> 20202021 3840
```
where:
- `110` is the assigned node ID for the app.
- `<0e08...>` is the Thread network credential operational dataset, truncated for readability.
- `20202021` is the PIN code set on the app.
- `3840` is the discriminator ID.

On the OTBR GUI, under the Topology tab, you can now see the two connected Thread nodes:
![image](https://github.com/canonical/openthread-border-router-snap/assets/11150423/1ef42a09-1cad-4241-bcf3-589aea016f0c)


## Control the device
Toggle the device on or off using the following command:
```bash
sudo chip-tool onoff toggle 110 1
```
where:

-   `onoff` is the matter cluster name
-   `on`/`off`/`toggle` is the command name.
-   `110` is the node id of the app assigned during the commissioning
-   `1` is the endpoint of the configured device

Upon successful execution, the green LED on the dongle (B) will turn on or off. 

## References

- https://developers.home.google.com/matter/vendors/nordic-semiconductor
- https://github.com/project-chip/connectedhomeip/tree/master/examples/lighting-app/nrfconnect
- https://github.com/project-chip/connectedhomeip/blob/master/docs/guides/chip_tool_guide.md#using-chip-tool-for-matter-device-testing