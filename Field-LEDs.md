For the 2014 game, Team 254 built a set of custom RGB LED controllers that could be used to control indicator LEDs on the field. These were used for the "hot goal" lights in the 2014 game and the "defense crossing" indicators in the 2016 game. In the 2016 game, an additional LCD monitor is used in place of LEDs to signal tower strength. The LEDs are designed to be inexpensive to produce, and reliable; they are not individually addressable.

_"Hot Goal" lights in 2014:_

![](https://media.team254.com/2016/08/8ec9079b-hotgoal.png)

## Controller
We have built three controller boxes, one for each of the red and blue alliances, and a spare. Each takes a 110V power connection and an ethernet connection to Cheesy Arena and has outputs for LEDs.

![](https://media.team254.com/2016/09/989607e6-Box.png)

#### Microcontroller
Each controller box contains a TI TM4C1294XL eval board ($20), which contains a microcontroller that can be programmed with an Arduino-like interface, and an ethernet interface. We built a breakout PCB for the microcontroller which takes 12V in, regulates the voltage down for the controller, and provides a connector for the LED controller board.

#### LED Controller
Each controller box contains a LED controller PCB (picture below). The PCB contains the LED driver chip, driving transistors, and a connector for a communication link to the microcontroller.

#### Power Supply
Each controller box is powered by a HP 12V Server Power Supply, Model HP 321632-501 ($10). These can be found inexpensively on eBay. After soldering a few pins together (instructions available on the internet), they provide almost 50A of 12V power.

## LED Strips

#### LEDs
We use 5050 LED strips, which can be found inexpensively on Amazon in 5m long strips ($10 / strip). [[link](https://www.amazon.com/dp/B00JQV6Q4I)] For connection reliability, we prefer not to splice strips together and to use uninterrupted strips as much as possible. The 2016 field uses (10) ~12' long strips, one under each defense. The 4' on each end of the strip is mounted on aluminum as detailed below. The middle section, which connects the two mounted strips, is blacked out with black heat shrink and/or gaffers' tape.

#### Mounting
The adhesive-backed 5050 strips are mounted on 1" x 1/8" aluminum bars, and secured in several places with clear heat shrink. Velcro (hook side) is placed on the back, and affixes the bars to the carpet. 

#### Cable
The LED Strips are connected to the controller box by 20 gauge stranded wire. We use Canare 4S6 speaker cable [[link](http://www.performanceaudio.com/item/canare-4s6-star-quad-speaker-cable-4-x-20-gauge-/533/)]. The LED strips have four conductors: red, green, blue, and +12V. Each cable is soldered to the pads on the end of the LED strip, covered in heat shrink, and strain relieved with zipties to the aluminum bar.

![](https://media.team254.com/2016/09/987a07e3-termination.png)

#### Connectors
For durability, we use 4-pin XLR connectors between the LED/cable assemblies and the controller box. The male (cable) connector is the Neutrik [NC4MXX](http://www.mouser.com/ProductDetail/Neutrik/NC4MXX/?qs=sGAEpiMZZMv0W4pxf2HiVxwZWAc2WDw0HhriOsAzeRA%3d). The female (PCB) connector is the Neutrik [NC4FBH](http://www.mouser.com/ProductDetail/Neutrik/NC4FBH/?qs=sGAEpiMZZMv0W4pxf2HiV9y0EyfHsAgRQKDM4fTWZK0%3d) ($4 / connector).

## Pictures

_Controller PCB with Female XLR Connectors:_

![](https://media.team254.com/2016/08/967c07d2-board.png)