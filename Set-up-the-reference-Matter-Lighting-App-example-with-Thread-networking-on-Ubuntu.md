This guide will walk you through building, running, and controlling the [Matter Lighting App example](https://github.com/project-chip/connectedhomeip/tree/6b01cb977127eb8547ce66d5b627061dc2dd6c90/examples/lighting-app/linux) with Thread networking on Ubuntu.

#### Tested Hardware
- Machine A
  - nRF52840 dongle as [Radio Co-Processor (RCP)](https://openthread.io/platforms/co-processor#radio_co-processor_rcp)
  - PC running Ubuntu Desktop 23.04 OS

- Machine B
  - nRF52840 dongle as RCP
  - PC running Ubuntu Desktop 23.04 OS
 
#### Environment Setup
- Machine A running
  - [OpenThread Border Router (OTBR) snap](https://snapcraft.io/openthread-border-router)
  - Matter Lighting App for Linux example

- Machine B running
  - OTBR snap
  - [Chip Tool snap](https://snapcraft.io/chip-tool)

#### Versions Tested in This Guide

| Component           | Upstream Commit/Version                                                                                                      | API Version                                                                                                              | snapstore channel |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| Matter lighting app | connectedhomeip [`6b01cb9`](https://github.com/project-chip/connectedhomeip/commit/6b01cb977127eb8547ce66d5b627061dc2dd6c90) | -                                                                                                                        | -                 |
| OTBR snap           | ot-br-posix [`thread-reference-20230119`](https://github.com/openthread/ot-br-posix/tree/thread-reference-20230119)          | [6](https://github.com/openthread/openthread/blob/thread-reference-20230119/src/lib/spinel/spinel.h#L380)                | latest/edge       |
| OTBR RCP firmware   | ot-nrf528xx [`00ac6cd`](https://github.com/openthread/ot-nrf528xx/tree/00ac6cd0137a4f09288b455bf8d7aa72d74062d1)             | [6](https://github.com/openthread/openthread/blob/9af0bfa60e373d81a5576b298d6664045870a375/src/lib/spinel/spinel.h#L420) | -                 |

### Step-by-step instructions:

#### 1. Run OpenThread Border Router Agent on Machine A

The lighting app communicates with OTBR agent via the dbus message bus. This is necessary to support the lighting app's Thread feature, as explained
[here](https://github.com/project-chip/connectedhomeip/tree/6b01cb977127eb8547ce66d5b627061dc2dd6c90/examples/lighting-app/linux#commandline-arguments).

Follow these steps to run OTBR agent:

1. Install and configure OTBR snap by referring [here](https://github.com/canonical/openthread-border-router-snap#readme)
2. Build and flash RCP firmware on an nRF52480 dongle, please refer this [link](https://github.com/canonical/openthread-border-router-snap/wiki/Setup-OpenThread-Border-Router-with-nRF52840-Dongle#build-and-flash-rcp-firmware-on-nrf52480-dongle)

Please note that the link provided there does not specify the exact commit for the RCP firmware. In this guide, we've chosen a specific compatible firmware commit for use with OTBR's version. For compatibility information, refer to the [Versions Tested in This Guide](#versions-tested-in-this-guide) section. 

Therefore, please use the following compatible commits instead:
```
git clone https://github.com/openthread/ot-nrf528xx.git
cd ot-nrf528xx
git checkout 00ac6cd0137a4f09288b455bf8d7aa72d74062d1
```
3. Plug the nRF52840 dongle into machine A, with the OTBR RCP firmware flashed
4. Start only the OTBR agent (the GUI is not required):
```bash
sudo snap start openthread-border-router.otbr-agent
```

For more details on running the snap and logging, refer [here](https://github.com/canonical/openthread-border-router-snap#run).

#### 2. Run a Matter Lighting App on Machine A

Build and run the [Matter lighting app example](https://github.com/project-chip/connectedhomeip/tree/6b01cb977127eb8547ce66d5b627061dc2dd6c90/examples/lighting-app/linux) natively. By doing so, you will be able to observe the lighting status (on/off) from the logs later.

To get started, follow these steps:

1. Install the Matter SDK with a shallow clone for the Linux platform:
```bash
git clone https://github.com/project-chip/connectedhomeip.git --depth=1
cd connectedhomeip
git checkout 6b01cb977127eb8547ce66d5b627061dc2dd6c90
scripts/checkout_submodules.py --shallow --platform linux
source scripts/activate.sh
```

2. Build the lighting app:
```bash
cd examples/lighting-app/linux
gn gen out/debug
ninja -C out/debug
```

3. Run the lighting app with Thread feature enabled:
```bash
./out/debug/chip-lighting-app --thread
```
#### 3. Form a Thread Network on Machine B
1. Install and configure OTBR snap by referring [here](https://github.com/canonical/openthread-border-router-snap#readme)
2. Plug the nRF52840 dongle with the OTBR firmware. This is the same firmware used on the dongle connected to machine A
3. [Start the OTBR snap](https://github.com/canonical/openthread-border-router-snap/wiki/Commission-and-control-a-Matter-Thread-device-via-the-OTBR-Snap#install-and-configure-the-otbr-snap) and [form a Thread network](https://github.com/canonical/openthread-border-router-snap/wiki/Commission-and-control-a-Matter-Thread-device-via-the-OTBR-Snap#form-a-thread-network)

#### 4. Pair the Matter Thread Lighting Device via Chip Tool on Machine B
Follow
[Commission and control a Matter Thread device via the OTBR Snap](https://github.com/canonical/openthread-border-router-snap/wiki/Commission-and-control-a-Matter-Thread-device-via-the-OTBR-Snap#pair-the-thread-lighting-device)
to pair the Matter Thread lighting device with the Thread network.

#### 5. Control the Lighting Device via Chip-Tool on Machine B
Read the "Control the Device" section on [Commission and control a Matter Thread device via the OTBR Snap](https://github.com/canonical/openthread-border-router-snap/wiki/Commission-and-control-a-Matter-Thread-device-via-the-OTBR-Snap#control-the-device) 
to control the lighting device.

Upon successful execution, the lighting status should be updated to "1/on" or "0/off" in the lighting app's logs:
```bash
$ ./out/debug/chip-lighting-app --thread
...
CHIP:DMG: Received command for Endpoint=1 Cluster=0x0000_0006 Command=0x0000_0002
CHIP:ZCL: Toggle ep1 on/off from state 0 to 1
```

### References
- [Commission and control a Matter Thread device via the OTBR Snap](https://github.com/canonical/openthread-border-router-snap/wiki/Commission-and-control-a-Matter-Thread-device-via-the-OTBR-Snap)
- [Setup OpenThread Border Router with nRF52840 Dongle](https://github.com/canonical/openthread-border-router-snap/wiki/Setup-OpenThread-Border-Router-with-nRF52840-Dongle)
- [Matter Linux Lighting Example](https://github.com/project-chip/connectedhomeip/tree/6b01cb977127eb8547ce66d5b627061dc2dd6c90/examples/lighting-app/linux#chip-linux-lighting-example)
- https://github.com/project-chip/connectedhomeip/issues/29738
- [OpenThread Border Router Snap](https://github.com/canonical/openthread-border-router-snap#readme)
  