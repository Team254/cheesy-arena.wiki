This page contains instructions for setting up Team 254's Cheesy Arena & AV equipment. This equipment is used at Chezy Champs and is available for rent for other off-season FIRST Robotics events.

## Scoring Table Configuration
Cheesy Arena is controlled from an approximately 32' long scoring table located field side.

![](https://media.team254.com/2016/09/89210785-ScoringTable.jpg)

Place the road case at the middle of the table with the network switch and AV patch panel facing away from the field. At Chezy Champs, the field technicians are located to the right of the road case (when facing the field). The MC, game announcer, and DJ are located to the left of the road case.

![](https://media.team254.com/2016/09/910c07bb-ScoringTable.png)

## Road Case Setup

![](https://media.team254.com/2016/09/905b07a1-ScoringTable.png)

## Computer 1 - Video Switcher

The video switcher computer is setup with two video outputs. The left output connects to the left monitor on the desk, and the right output connects to input 1 of the switcher. The computer runs an application (Edgecase) which restricts the mouse from moving between displays unless the ctrl key is held.

#### Switcher Control Utility

TBD

#### Audience Display Setup

Use the physical buttons on the front of the switcher to switch the auxiliary output to input 1. Open a Chrome window pointed to the audience display (http://10.0.100.1:8080/displays/audience) and move this to the second video output (on the auxiliary screen). Full screen the Chrome window and move back to the other screen.

In the Blackmagic control utility, configure the overlay using the downstream key settings shown in the image below. Ensure that the "On Air" button under "DSK1" is selected.

![](https://media.team254.com/2016/09/984707e2-DSK.png)

#### Webcast Setup

## Computer 2 - Cheesy Arena Computer

The road case contains a Mac Mini computer which runs the Cheesy Arena event server. The server contains a Cheesy Arena installation within a Dropbox folder, so that the database is backed up in case of computer failure. The event database is stored in the "event.db" SQLite file within the Cheesy Arena installation.