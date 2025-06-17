If you plan to run an event using Cheesy Arena and your own networking equipment, this page explains how to configure it.

### Basic networking
You can run a scrimmage or offseason event with an off-the-shelf WiFi router that supports WiFi 6E; all robots will connect to the same SSID and all driver stations on the same wired network, instead of being isolated to their own virtual networks as is the case at an official event. Follow these basic steps:
1. Configure the router to assign DHCP addresses in the 10.0.100.x range, with a subnet mask of 255.255.255.0.
1. Configure any SSID and WPA key on the router, and connect all driver stations to Ethernet ports on the same physical network.
1. Read [this guide from WPI](https://docs.wpilib.org/en/stable/docs/software/driverstation/programming-radios-for-fms-offseason.html) on how to set up the FRC Radio Configuration Utility to program robot radios at such an event.
1. Ensure the Cheesy Arena server is configured to have:
   - a static IP address of `10.0.100.5`
   - a network mask of `255.0.0.0`
   - a gateway address of `10.0.100.3`
1. You must assign the driver station:
   - a static IP address `10.xx.yy.5` 
   - a subnet mask of `255.0.0.0` 
   - a gateway address of `10.xx.yy.4`

   Detailed instructions are found [here](https://github.com/Team254/cheesy-arena/wiki/Configuring-Static-IPs-for-Teams).

_Note: chances are your WiFi router/AP won’t have enough ports to connect everything so you’ll want an unmanaged switch.  We used [this one](https://www.amazon.com/TRENDnet-Unmanaged-Switching-Protection-TEG-S80G/dp/B001QUA6RA) without any issues._

### Advanced networking
Two specific pieces of networking equipment are needed to implement the setup described in [Advanced Networking Concepts](Advanced-Networking-Concepts):
* A Vivid-Hosting VH-113 access point (or a VH-109 radio converted to AP mode by loading with the appropriate firmware as described [here](https://frc-radio.vivid-hosting.net/access-points/vh-109-to-vh-113-conversion))
* A Cisco Catalyst 3500-series Layer 3 managed switch (Chezy Champs uses the WS-3560G-48TS-E)

The access point is available from [WestCoast Products](https://wcproducts.com/products/frc-radio), and the switch is end-of-lifed and can be obtained relatively inexpensively from sources such as eBay.

While only the Vivid-Hosting AP is known to work well with the Vivid-Hosting robot radios and this network model, for the switch equivalent results can most likely be obtained with other Cisco models and versions of IOS but not exactly the same. The important requirements for the switch are that it support VLANs and inter-VLAN (Layer 3) routing.

#### Access point setup
1. Update the access point's firmware to the latest version of the "Offseason AP" variant, available [here](https://frc-radio.vivid-hosting.net/access-points/fms-ap-firmware-releases).

The access point should now be reachable at `10.0.100.2`. You can check its status page at http://10.0.100.2/configuration.

#### Switch setup
1. Replace the switch startup configuration with [switch_config.txt](https://github.com/Team254/cheesy-arena/blob/master/switch_config.txt)

Consult the specific device's documentation for the factory-default IP address and login credentials. See [Default IP Addresses and Credentials](Default-IP-Addresses-and-Credentials) for these values after loading the Cheesy Arena configuration.