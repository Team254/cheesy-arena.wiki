The Cheesy Arena Audience Display overlay runs on one of the Mac Mini computers in the road case (Computer 1: Video Switcher / Overlay Computer). Once the overlay is setup on the overlay computer, it should never need to be touched during the day.

Use the physical buttons on the front of the switcher to switch the auxiliary output to input 1. Open a Chrome window pointed to the audience display (http://10.0.100.1:8080/displays/audience) and move this to the second video output (on the auxiliary screen). Note that the Edgecase utility restricts mouse movement - hold the Ctrl key to move to the second monitor. Full screen the Chrome window and move back to the other screen.

In the Blackmagic control utility, configure the overlay using the downstream key settings shown in the image below. Ensure that the "On Air" button under "DSK1" is selected. Note that Cheesy Arena is setup to use Luma Keying (hide areas that are black), not Chroma Keying.

Note that the overlay computer does not have an audio output. To hear the start and end of match sounds, run a seond instance of the audience display in a minimized window on the second computer (Computer 2: Cheesy Arena), which has an audio output to the event audio mixer.

![](https://media.team254.com/2016/09/983307dd-3.png)