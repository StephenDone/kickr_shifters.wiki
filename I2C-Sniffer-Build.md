An I2C sniffer is really useful to see what data is actually going across the bus and gain an understanding of how I2C works. This helped me get my I2C calls just right in my python test script.

To build the sniffer, you need a RP2040 board, some heat shrink and half a Stemma QT cable.

I used a [[Waveshare RP2040-one | Useful-Links#waveshare-rp2040-one]]

You then need [[this software | Useful-Links#githubcomjjsch-devpico_i2c_sniffer]]

The IO pins you need to connect the Stemma QT cable to are detailed at the above link.
The signals need to be matched to the [[Stemma QT pinout | Cabling#stemma-qt-pinout]]


![IMG_9877](https://github.com/StephenDone/kickr_shifters/assets/68420912/28ff13cb-161a-4308-a024-29d6bf0b103c)
