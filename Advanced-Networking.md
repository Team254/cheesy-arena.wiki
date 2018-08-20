Cheesy Arena has support for advanced network security. This mode of operation isolates each team on the field to its own virtual LAN and wireless SSID, making it more difficult for teams or audience members to interfere in the communications of other robots.

#### Concepts
The FRC control system operates by this mechanism: the driver station sends a control packet to the robot, and the robot responds with a status packet; this happens 50 times per second. The mechanism is the same whether operating standalone, or connected to the field management system on an FRC field. What changes on an FRC field is that the FMS is sending control packets to the driver station, and the driver station is responding with status packets, in addition to the DS-robot communication. The FMS control packets indicate which enable/disable and auto/teleop modes the robot should operate in, and the DS status packets contain information about the robot link status, as well as the battery voltage, trip time, and other statistics. The FMS never communicates directly with the robot, but receives information about it from the driver station.

In order to securely operate six robots at a time on the playing field, the FMS needs to provide six virtual local area networks (VLANs) between the driver stations and robot radios; in addition, the FMS needs to be able to talk to each of the driver stations. This calls for a fairly complicated network setup, using an access point and a managed switch.

At the start of an event, each team's radio needs to be programmed with a unique SSID (the team number) and WPA key (a random eight-character alphanumeric string). When each match is loaded, the access point tears down its previous configuration and sets up six SSIDs, using the team numbers and WPA keys for the six teams in the match. Contrary to popular belief, only one wireless network is present and broadcasting on one channel; the six SSIDs are multiplexed over that channel. Each SSID is mapped to a unique VLAN corresponding to one of the six alliance stations, and the Ethernet cable that runs from that alliance station, that the driver station is plugged into, to the managed switch, connects to a port that is mapped to the same VLAN. In this way, the driver station and robot can communicate privately, without having access to the other team's VLANs. However, when the FMS sends a control packet to one of the driver stations, the managed switch is able to route it between VLANs to the correct endpoint.

#### Equipment
For Cheesy Arena, we used a Linksys WRT1900ACS access point and a Cisco Catalyst WS-3560G-48TS-E managed switch. The access point is readily available from multiple vendors, and the switch is end-of-lifed and can be obtained relatively inexpensively from sources such as eBay.

The access point is loaded with the [VLAN variant of OpenWRT](https://usfirst.collab.net/sf/frs/do/viewRelease/projects.offseasonfms/frs.2017_fms_offseason.2017_linksys_ap_image_with_vlan) released by FIRST. [access_point_config.tar.gz](https://github.com/Team254/cheesy-arena/blob/master/access_point_config.tar.gz) in the repo contains the baseline configuration for the AP, while Cheesy Arena configures the specific team SSIDs and WPA keys via SSH when each match is loaded.

The switch is loaded with Cisco IOS version 12.2. [switch_config.txt](https://github.com/Team254/cheesy-arena/blob/master/switch_config.txt) in the repo contains the baseline configuration for the switch, while Cheesy Arena configures the specific team VLAN interfaces via Telnet when each match is loaded.

While only the Linksys AP model noted above is known to work well with the Open Mesh robot radios and this network model, for the switch equivalent results can most likely be obtained with other Cisco models and versions of IOS but not exactly the same. The important requirements for the switch are that it support VLANs and inter-VLAN (Layer 3) routing.

#### Setup instructions
1. Obtain a Linksys WRT1900ACS access point
1. Flash the AP firmware with the [VLAN variant of OpenWRT](https://usfirst.collab.net/sf/frs/do/viewRelease/projects.offseasonfms/frs.2017_fms_offseason.2017_linksys_ap_image_with_vlan) provided by FIRST
1. Replace the AP configuration with [access_point_config.tar.gz](https://github.com/Team254/cheesy-arena/blob/master/access_point_config.tar.gz)
1. Obtain a Cisco Catalyst WS-C3560G-48TS-E switch or the equivalent
1. Replace the switch configuration with [switch_config.txt](https://github.com/Team254/cheesy-arena/blob/master/switch_config.txt)
1. Configure your Cheesy Arena event with the AP and switch addresses and passwords

        Default AP address: 10.0.100.3
        Default AP user: root
        Default AP password: 1234Five
        Default switch address: 10.0.100.2
        Default switch password: 1234Five

1. Wire the field in accordance with the port map below

#### Switch port map
The below diagram shows how the ports in the configuration for the switch and access point are mapped for use with Cheesy Arena. The colors indicate the color-coding of the Ethernet cable runs to each end of the field, for convenience.

<img src="https://i.imgur.com/hI3sdvR.png" />