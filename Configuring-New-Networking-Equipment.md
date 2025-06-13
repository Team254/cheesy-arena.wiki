If you plan to run an event using Cheesy Arena and your own networking equipment (instead of renting from Team 254), this page explains how to configure it.

### Basic networking
You can run a scrimmage or offseason event with any off-the-shelf WiFi router; all robots will connect to the same SSID and all driver stations on the same wired network, instead of being isolated to their own virtual networks as is the case at an official event. Follow these basic steps:
1. Configure the router to assign DHCP addresses in the 10.0.100.x range, with a subnet mask of 255.255.255.0.
1. Configure any SSID and WPA key on the router, and connect all driver stations to Ethernet ports on the same physical network.
1. Read [this guide from WPI](https://docs.wpilib.org/en/stable/docs/software/driverstation/programming-radios-for-fms-offseason.html) on how to set up the FRC Radio Configuration Utility to program robot radios at such an event.
1. Ensure the Cheesy Arena server is configured to have:
   - a static IP address of `10.0.100.5`
   - a network mask of `255.0.0.0`
   - a gateway address of `10.0.100.3`
1. You must assign the driver station:
   - a static IP address `10.xx.yy.5` 
   - a subnet mask of `255.0.0.0` \
   - a gateway address of `10.xx.yy.4`

   Detailed instructions are found [here](https://github.com/Team254/cheesy-arena/wiki/Configuring-Static-IPs-for-Teams).

_Note: chances are your WiFi router/AP won’t have enough ports to connect everything so you’ll want an unmanaged switch.  We used [this one](https://www.amazon.com/TRENDnet-Unmanaged-Switching-Protection-TEG-S80G/dp/B001QUA6RA) without any issues._

### Advanced networking
Two specific pieces of networking equipment are needed to implement the setup described in [Advanced Networking Concepts](Advanced-Networking-Concepts):
* A Vivid-Hosting VH-113 access point (supported in 2024+) or Linksys WRT1900ACS access point (not supported starting in 2025)
* A Cisco Catalyst 3500-series Layer 3 managed switch (Chezy Champs uses the WS-3560G-48TS-E)

The access point is readily available from multiple vendors, and the switch is end-of-lifed and can be obtained relatively inexpensively from sources such as eBay.

While only the Linksys AP model noted above is known to work well with the Open Mesh robot radios and this network model, for the switch equivalent results can most likely be obtained with other Cisco models and versions of IOS but not exactly the same. The important requirements for the switch are that it support VLANs and inter-VLAN (Layer 3) routing.

#### Access point setup
1. Flash the AP firmware with the [VLAN variant of OpenWRT](https://usfirst.collab.net/sf/frs/do/viewRelease/projects.offseasonfms/frs.2017_fms_offseason.2017_linksys_ap_image_with_vlan) provided by FIRST
1. _**NEW IN 2024**_: Install the HTTP API on the AP by following the instructions at https://github.com/patfair/frc-radio-api.

#### Alternative Access point setup
(Because I wasn't able to get the above to work.)
1.  Download latest verion of OpenWRT from www.openwrt.org.  I used this: [OpenWRT](https://firmware-selector.openwrt.org/?version=19.07.7&target=mvebu%2Fcortexa9&id=linksys_wrt1900acs) for WRT1900ACS
1.  Once that is flashed and working you can use the admin page on the device (192.168.1.1) to upload [access_point_config.tar.gz](https://github.com/Team254/cheesy-arena/blob/master/access_point_config.tar.gz) as a configuration (not firmware)

_Note: if the AP doesn't boot, don't panic.  The AP keeps a backup image of the factory firmware/previous working.  You can reset it by:  turning the AP off.  Then turn it on and wait 3 seconds, then turn it off.  Do this 3 times in a row.  Then turn it on for the 4th time and the AP will boot off the other firmware._

#### Switch setup
1. Replace the switch startup configuration with [switch_config.txt](https://github.com/Team254/cheesy-arena/blob/master/switch_config.txt)

_I have a mostly working version of a config file for a Cisco 3850 48 port.  Once I figure out the last issue (Internet uplink) I will share it.  If you need it ASAP feel free to message me on CD (hollisms).  The robot part is all working and I'm bridging out to the Internet from the FMS until I have time to go back and find my mistake._

Consult the specific device's documentation for the factory-default IP address and login credentials. See [Default IP Addresses and Credentials](Default-IP-Addresses-and-Credentials) for these values after loading the Cheesy Arena configuration.