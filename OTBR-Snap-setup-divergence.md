This page documents the differences between the setup of OpenThread Border Router using the snap from the upstream code.
It is written with respect to [thread-reference-20230119](https://github.com/openthread/ot-br-posix/tree/thread-reference-20230119). 

The setup is driven by the [scripts/setup](https://github.com/openthread/ot-br-posix/blob/thread-reference-20230119/script/setup) script, which sources several other scripts from the parent directory.
The setup involves **build** and **staging** logic.

In summary, the following upstream actions are the major cause for differences:
- Mixed build and staging code. The snap has independent build and runtime logic.
- Dynamic systemctl service creation and management. The services are part of the snapcraft definition.
- Direct firewall in-memory system file manipulations. The snap uses iproute2 CLI and firewall-control snap interface.


| Script | Function | Description | Snapped |
|--------|----------|-------------|---------|
| _initrc | before/after hooks | Loading platform defaults from [examples/platforms](https://github.com/openthread/ot-br-posix/tree/thread-reference-20230119/examples/platforms) | Y for build<br>N for staging: the snap assumes Ubuntu defaults and performs the relevant setup |
| _initrc | die, have, have_or_die, with, without | Util functions used in other scripts | Y |
| _sudo_extend | extend_sudo_timeout | Extends sudo timeout to 2 hours | N: sudo not used in the snap |
| _swapfile | setup_swapfile | Creates swap files to allow build on platforms with limited RAM | N: the snap build does not manipulate the host OS |
| _disable_services | disable_services | Disables various external services | N: the snap does not manipulate external services |


    otbr_uninstall
    border_routing_uninstall
    network_manager_uninstall
    dhcpv6_pd_uninstall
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
