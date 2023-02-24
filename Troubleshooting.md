# Troubleshooting
At this moment, there are known problems:
* Wrong display I2C address
* Python program can't connect

## Wrong display I2C address
Popular problem. It appears if connection not stable, or display connected to wrong ports. Possible solutions:
1. Check the wiring: maybe display connected to other pins.
2. If wiring is ok, check the I2C pins for your board: for AtMega328 it's `A4` and `A5` maybe, if you own a clone of AtMega328 or different board, I2C pins can be different.
3. Check the I2C address of the display: many problems about it. To inspect it, use some `I2C finders`.

## Python program can't connect
It depends on the OS, USB cable, and drivers. Possible solutions:
1. Check your OS (that's not difficult to see): if you use Linux or MacOs, we are sorry 😕 program does not support that OSes.
2. Check the drivers: have you installed the CH340 driver? If not, install it!
3. Check your USB cable. Of course, if you uploaded the sketch, you used USB-DATA cable.But you can't use power-only cable for this device. **It transports data!**


***
For this moment, that's all troubles. If it's not, write them in the `Issues` tab.