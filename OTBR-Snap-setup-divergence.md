This page documents the differences between the setup of OpenThread Border Router using the snap from the upstream code.
It is written with respect to [thread-reference-20230119](https://github.com/openthread/ot-br-posix/tree/thread-reference-20230119). 

The setup is driven by the [scripts/setup](https://github.com/openthread/ot-br-posix/blob/thread-reference-20230119/script/setup) script, which sources several other scripts from the parent directory.
The setup involves **build** and **staging** logic.

In summary, the following upstream actions are the major cause for differences:
- Mixed build and staging code. The snap has independent build and runtime logic.
- Dynamic systemd service creation and management. The services are part of the snapcraft definition.
- Direct firewall in-memory system file manipulations. The snap uses iproute2 CLI and firewall-control snap interface.

The following table explains the differences, in the same order appearing in the setup script.

| Script | Function | Description | Snapped |
|--------|----------|-------------|---------|
| _initrc | before/after hooks | Load platform defaults from [examples/platforms](https://github.com/openthread/ot-br-posix/tree/thread-reference-20230119/examples/platforms) | Y for build<br>N for staging: the snap assumes Ubuntu defaults and performs the relevant setup |
| _initrc | die, have, have_or_die, with, without | Util functions used in other scripts | Y |
| _sudo_extend | extend_sudo_timeout | Extend sudo timeout to 2 hours | N: sudo not used in the snap |
| _swapfile | setup_swapfile | Create swap files to allow build on platforms with limited RAM | N: the snap build does not manipulate the host OS |
| _disable_services | disable_services | Disable various external services | N: the snap does not manipulate external services |
| _otbr | otbr_uninstall | Stop, kill, disable systemd services.<br>Remove files listed in install_manifests.txt<br>Reload systemd daemon to apply changes. | N: snap services are managed together with the snap's lifecycle |
| _border_routing | border_routing_uninstall | Remove accept_ra file<br> Re-enable DHCPCD IPv6 | N: config not persisted across reboots. Disconfigure logic not implemented in remove hook.<br>N: DHCPCD not disabled by snap; see [limitations] |
| _network_manager | network_manager_uninstall | Create, start, enable network manager, among other configurations | N: not needed for Ubuntu; see [limitations] |
| _dhcpv6_pd | dhcpv6_pd_uninstall | Manipulate DHCPv6-PD configuration | N: not needed for Ubuntu; see [limitations] |

    nat64_uninstall
    dns64_uninstall
    rt_tables_uninstall
    ipforward_uninstall
    firewall_uninstall

    firewall_install
    ipforward_install
    rt_tables_install
    nat64_install
    dns64_install
    network_manager_install
    dhcpv6_pd_install
    border_routing_install
    otbr_install


[limitations]: https://github.com/canonical/openthread-border-router-snap/issues/16