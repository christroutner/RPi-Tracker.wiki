This page documents additional features that are not turned on by default.

## AP Mode via Jumper
Here is a use case that presents a significant challenge: If the RPi is configured as a wireless client and then the device is taken out into the field (away from the wifi hotspot), how do you switch the device back into access point (AP) mode so that your cell phone can talk to the RPi directly? You can't. Not unless you have a keyboard and monitor handy.

A solution has been developed to address this issue: A simple jumper placed between GPIO pin 21 and the ground pin. These are the last two pins on the GPIO header. By enabling the *AP Mode via Jumper* feature, you can switch your RPi-Tracker back into AP mode with factory-default settings. The instructions below are also listed in the [gpio Readme](https://github.com/christroutner/RPi-Tracker/tree/master/gpio).

To enable this feature, do the following:

1. Copy the file `gpio/rpi-tracker.dtb` to the `/boot/overlays` directory

2. Add this line to the file `/boot/config.txt`:
`device_tree_overlay=overlays/rpi-tracker.dtb`

3. To test the GPIO, run the file `gpio/readGPIO21.js` with node. It will read the pin and display its value on the console. You can toggle the pin state by jumpering GPIO21 to the ground pin (right next to it).

4. Open the `assets/server_settings.json` file. Set the field `internalPullupConfigured` to "true". Remember to use quotes ("") around true.

The RPi will now boot into AP mode when the jumper connects GPIO pin 21 to ground.

This image illustrates where GPIO pin 21 is located:
![RPi GPIO Pin Map](https://www.raspberrypi.org/magpi/wp-content/uploads/2015/10/construction_01.jpg)