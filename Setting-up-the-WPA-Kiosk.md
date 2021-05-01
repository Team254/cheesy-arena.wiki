If using advanced network security at your event, teams can program their robot radios using the same utility that is used at official FRC events. Note that this is different from the configuration utility provided to teams for home use; you can obtain a copy only by reaching out to the FTA supporting your event.

### Usage instructions
1. Ensure advanced network security is enabled in the Cheesy Arena `Setup -> Settings` page.
1. Ensure WPA keys have been generated for all teams on the `Setup -> Team List` page.
1. Download the WPA key file using `Report -> WPA Keys`.
1. Install the FRC Event Radio Kiosk on a Windows computer that has an Ethernet port.
1. Open the Kiosk and follow the instructions to set up your event.
1. Set the event name as the event code (**CC19**)
1. Name the WPA key file **eventcode_keys** (**CC19_keys**)
1.  Select the WPA key file downloaded from Cheesy Arena when prompted.

### Alternative instructions using the normal radio utility
1.  Follow the process above to get the WPA Keys.
1.  Launch the [FRC Radio Configuration Utility](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html)
1.  Remember to disable "extra" network adapters (except for the one you are using to connect the laptop to the radio) prior to launching the utility.  If the utility didn't work you probably didn't DISABLE the WIFI adapter.  DISABLE not disconnect.  Point made?
1.  Inside the FRC Radio Configuration Utility select Tools --> FMS Offseason Mode
1.  Put the team number for the SSID popup
1.  Put the WPA key from the WPA Key list for that team
1.  Put the team number in the team number box
1.  Click Configure

_Note: If that doesn't work and you are 100% sure you complied with the DISABLE "advice", then you may need to flash the radio and repeat the process._

_Also, notice that this places the Robot Radio (RR) into bridging mode.  So, the drive station will NOT see the RR.  When the RR is powered up it is constantly trying to connect to field AP (WRT1900ACS).  So, have that part working first._