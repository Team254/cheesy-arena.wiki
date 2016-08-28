Note: This page is obsolete; Cheesy Arena now implements the 2015 FMS protocol.

The 2015 FIRST FMS uses dynamic addressing and mDNS; however, the protocol by which it does so has not been documented or reverse-engineered. As a result, in order to use Cheesy Arena with the 2015 control system, all teams must assign static IP addresses to their roboRIOs and driver stations. When a team arrives at an event using Cheesy Arena, they should follow these four steps:

1. Program the robot radio using the WPA Kiosk, in the same way as during the competition season.

1. Assign the roboRIO a static IP address of 10.xx.yy.2 with a subnet mask of 255.0.0.0. To do this, turn on the robot, tether the driver station or any other computer to the robot radio, and navigate to http://roboRIO-xxyy.local in a browser to open the web configuration interface (where xxyy is the team number). Reboot the robot for the change to take effect.

    ![](http://i.imgur.com/jyImBje.png)

1. Assign the driver station a static IP address of 10.xx.yy.5 with a subnet mask of 255.0.0.0, where xx and yy are the first two and last two digits of the team number.

    ![](http://i.imgur.com/7qYpmB7.png)

1. Configure the Driver Station program to use the *'15 DS, '14 FMS* protocol option. This setting is not saved when the Driver Station program is closed, so it will need to be set again after each restart.

    ![](http://i.imgur.com/IjNPVeN.png)