# Setup
1. Plug in the UPS electrical cable (male power connector) to power
2. Press the Power button on the UPS (front of the AV rack, bottom, inside the plastic cover)
3. Turn on the two Mac Minis by pressing the two power buttons on the front center of the AV rack
4. Connect the monitors
    1. Power: Connect all four monitors to the Belkin power strip inside the AV box.
    2. Connect the “Video Switcher” monitor (the leftmost monitor) to the “Switcher Monitor” HDMI connector (the rightmost      HDMI connector) on the back of the AV rack.
    3. Connect the “Multiview” monitor to the “Multiview Output” HDMI connector on the back of the AV rack.
    4. Connect the “Auxiliary” monitor to the “Auxiliary Output” HDMI connector on the back of the AV rack.
    5. Connect the “Cheesy Arena” monitor to the “Cheesy Arena Computer” HDMI connector on the back of the AV rack.
5. Connect an Ethernet cable connected to Internet to the “Internet Input” Ethernet connector.
6. Cisco Router (in AV drawer on front)
    1. Connect the Cisco router power port (barrel jack on the bottom of the router) to the “Cisco Access Point Power Supply” cable inside the AV rack.
    2. Screw in all six antennas to the top of the router. Make sure all blue dots on the antennas face outward from the router.
    3. Connect the Cisco router’s Ethernet port (on the bottom of the router) to the GBIC (interface card) port on the Cisco switch (in the cabinet).
7. Connect the “Audio Output” RCA connectors to one of the audio mixer inputs.
8. Connect one of the audio outputs from the mixer to the “Audio Input From Mixer” RCA connectors.
9. Turn on the Teradek VidiU video streamer (in back of AV rack, slide switch on back) and enter streaming settings
10. Teradek Wireless HDMI/SDI receiver (in drawer)
    1. Connect the Teradek receiver to the “Teradek Wireless Video RX Power Adapter” cable
    2. Connect the HDMI output on the Teradek receiver to the “IN 2” HDMI input on the back of the AV rack
    3. For optimal quality, place the Teradek receiver on top of the rack or in line of sight of the transmitter. If possible, a tripod stand will be very beneficial.
    4. **Twist the transmitter/receiver such that the Teradek transmitter and receiver are parallel to each other. Make sure no people are in between the line of sight of both.**
11. Connect video outputs from cameras to the AV switcher (connectors on back of the AV rack)
    1. Teradek receiver (should be already plugged in): IN 2 (HDMI)
    2. Full-field camera: IN 6 (SDI)
    3. GoPro cameras: IN 7, 8 (SDI)
    4. Any other cameras: SDI 3, 5
    5. For long cable runs, use SDI cables. If the corresponding input on the AV rack is HDMI, use an SDI-HDMI converter. If the output of the camera/source is HDMI, use an HDMI-SDI converter. Both should be in the AV drawer.
12. Driver stations, driver station display Ethernet- See: https://github.com/Team254/cheesy-arena/wiki/Advanced-Networking
13. Headphone Monitor Amp- This is for monitoring the webcast audio levels.
    1. Connect the headphone amp power adapter to the Belkin power strip. Connect the other input to the 12 V connector on the headphone amp.
    2. Connect the “Headphone Amp Out” connector on the back of the AV rack to the “INPUT” connector on the headphone amplifier.
    3. Connect a pair of headphones (not included) to one of the four outputs. Adjust volume for comfort. This is the webcast audio output.
14. Make sure ATEM Production Studio 4K is open on the Video Switcher computer.
15. Double-click the “Start Cheesy Arena” shortcut on the Cheesy Arena computer.
16. Set up the overlay keying
    1. Open a Chrome window on the Video Switcher computer to 10.0.100.5:8080/displays/audience. Drag the window to the     right while holding down the Control key (EdgeCase). Maximize the window. Do not disturb this window during the event.
    2. On the ATEM Software’s right panel, select “Downstream Key 1,” then “Key 1.” Set the “Fill Source” and “Key Source” settings both to the “Overlay(1)” input. Set the Clip setting to 10% and the Gain setting to 100%. Both are sliders.
    3. To turn the overlay on, go to DSK 1 (main window) and click “On Air.” The button should be red.
If you want the overlay to toggle on/off with your next transition, click “Tie.”
17. On the Cheesy Arena computer, open a Chrome window to the same URL above for game sounds. Minimize this window; do not disturb over the course of the event.
18. More instructions can be found in the Cheesy Arena Wiki page: https://github.com/Team254/cheesy-arena/wiki
If you have any questions, please contact Nick Eyre, Maxwell Yun, or Travis Covington.

#Good to know
1. Familiarize yourself with preview-program editing
    * This is operated by switching between the “Preview” and “Program” views. The “Program” view is what will be fed to the projector, webcast, displays, etc. The “Preview” view allows you to load up a video source.
    * The Preview and Program displays as well as the eight inputs are displayed on the Multiview monitor. On the inputs, if the input is surrounded by a red box, the input is on the Program output and should not be altered. If the input is surrounded by a green box, the input is on the Preview display and is ready for your edit.
    * To make edits, you switch between “Preview” and “Program.” To do this, you can hit the spacebar for a hard cut or the enter key for a smooth transition (e.g. a film dissolve, a dip to a color, or a pattern transition)
    * You use the numpad or the buttons in the ATEM software to control the preview or program outputs. It is typically better to control the preview window and switch between the preview and program.
    * Before the actual tournament, get practice using the switcher.
2. Set up split-screen view
    * On the ATEM Software’s right panel, select “Upstream Key 1”, then the “Pattern” tab. Set the fill source to one of your desired split-screen inputs (i.e. one of the GoPro cameras).
    * Set the “Size” dragger to 50%. If you’d like, select the “Invert Pattern” check box to flip the key but keep the inputs the same.
    * In the “Preview” panel, select the other desired split-screen input. Click Next Transition → Key 1. The split-screen view should appear in your “Preview” window.
    * When you go through your next transition, the split-screen window will appear on “Program.” Before you cut back to non-split-screen view, be sure to turn off the upstream key!
3. Play videos and audio
    * On the “Cheesy Arena” computer, load up the desired video file in QuickTime. Drag the video to the right display (on Video Playback).  
     It can help to set the ‘Auxiliary’ monitor to display Source 4 (the second monitor for the Cheesy Arena computer) using the buttons on the switcher or the software.
    * RECOMMENDED: Change the transition style to “DIP.” In the right panel, select “Color Generators,” and make the luminosity 0 (for black). This is in effect a dip to black transition.
    * Load the “Video Playback (4)” input in Preview.  
      **Make sure the video application is selected on the Cheesy Arena computer!**
    * When ready, hit “enter.” on the switcher keyboard. At the same time, hit the spacebar on the “Cheesy Arena” computer keyboard. The video should play on the program output.
4. Setting direct cut or change preview
    * In “Transition Style,” you can change what the numpad does. You can set the numpad to change the preview panel or cut the program to the typed input directly.
    * It is highly recommended to set the numpad to change the preview. To do this, make sure the Transition Style → Cut button is not red. If it is, then the numpad will change the program directly (not recommended). To toggle this setting, hold the Control keyboard button and click the Transition Style → Cut button at the same time.
5. Audio mixer
    * This is only used to control the webcast sound. The microphones, music, and game sounds all feed into the audio switchboard, which is then fed into the BlackMagic switcher. The BlackMagic switcher output is then fed to the webcast.
    * On the bottom of the software, select the “Audio” tab. There are sliders for the various inputs, as well as “On/Off” buttons on the bottom to control whether the audio input is on. The camera audio inputs can be used to mix in audience sounds for the webcast. The full field camera microphone is the best one to use for audience sounds.
    * Use the sliders at your own discretion. Use the headphone monitor to keep an ear on audio levels.

