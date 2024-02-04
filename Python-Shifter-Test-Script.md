This script will access a KICKR Shifter or DIY KICKR Shifter over the I2C bus.

It is configured to work 'out of the box' with a Raspberry PI 4B.

<img src="https://github.com/StephenDone/kickr_shifters/assets/68420912/190dbfa1-57cb-4b39-b279-05bbb5eb6da0" width="30%" />

Just run `python kickr_shifter.py` and you should get an output like the following...

![image](https://github.com/StephenDone/kickr_shifters/assets/68420912/0398b3ab-1a73-417f-8981-2d107c0bce2e)

Pressing the various buttons on the shifters should show the individual *button down* and *button up* events.

If you unplug the shifter, the script will show I2C I/O errors until a shifter is plugged in.