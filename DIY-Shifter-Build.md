This page details how to build your own shifter module.

All you need is an [[Adafruit TCA4818 Module | Useful-Links#adafruit-tca8418-keypad-matrix-and-gpio-expander-breakout---stemma-qt--qwiic]], some 10k resistors and your choice of SPST normally open, non-latching switches - like a door bell.

## Specification
There need to be 10k pull-up resistors on pins C8, C9 and R2 to R7.
The shifter switches are connected between each of R2-R7 and ground.
Pins C0 to C7 and R0 & R1 are not used.

### Pin C9 Function
|C9 State|Function|
|-|-|
|High|Right Shifter|
|Low|Left Shifter|

### Pin C8 Function
I would love to know! This needs to be pulled high for proper operation.

My guess is that this is reserved as a secondary 'ID' pin for a future shifter product - tri-bar shifters for that third shifter port perhaps?

### Switch Configuration
|Pin|Left Shifter|Right Shifter|
|-|-|-|
|R2|Brake|Brake|
|R3|Hood Top Forward|Hood Top Back|
|R4|Hood Top Back|Hood Top Forward|
|R5|Gear Inner|Gear Inner|
|R6|Gear Outer|Gear Outer|
|R7|Hood Inner|Hood Inner|

Note that the connection to the hood top buttons is reversed between left and right shifters. I think this is because the same switch PCB is used on both shifters, but due to the mirror image of the layout, the PCB is upside down on the right shifter - probably reduces the number of parts on the [[BOM|https://en.wikipedia.org/wiki/Bill_of_materials]].

## Prototype
Below is an image of this module on a breadboard.

![IMG_9860 (1)](https://github.com/StephenDone/kickr_shifters/assets/68420912/e18d723e-a273-4048-b339-5114f78944f5)

In this image, C9 is grounded, so this board behaves as a left shifter.

R5 is also grounded, so this is equivalent to the smaller, inner gear shift paddle being pressed.