![RPi-Tracker](http://crumbshare.net/images/rpi-tracker.jpg)

The RPi-Tracker software combines a Raspberry Pi and a [BU-353 USB GPS](http://store.rpiovn.com/index.php/product/globalsat-bu-353-s4-usb-gps-receiver-black/) to create a simple tracking device. This can run as a stand-alone tracking device that produces log files in GeoJSON, GPX, and KML formats. It can also automatically sync with the [Crumb Share](http://crumbshare.com/) service for easy uploading and sharing of track data. The RPi-Tracker was developed in conjunction with Crumb Share in order to make it easy for travelers to share their adventures.

# Overview
The RPi-Tracker software is designed to make the Raspberry Pi mimic a wireless hotpot or [Access Point](https://en.wikipedia.org/wiki/Wireless_access_point) (**AP**). This allows the RPi to communicate directly with a cell phone, notebook, or laptop. The user interface is a webpage served by the RPi. Simply connect to the RPi as you would to any wireless hotspot and bring up this URL in your browser: `http://192.168.42.1`

The RPi-Tracker can be used as a stand-alone tracking device, but it was designed to work with [Crumb Share](http://crumbshare.com/). Files can be uploaded to [your Crumb Share account](http://crumbshare.net/createaccount) manually or the device can sync up automatically. In order to sync automatically, the tracker needs to connect to the internet. The easiest way to do that is to switch the RPi's WiFi from access point (AP) mode back into a normal wireless client mode to connect it to a local WiFi hotspot. 

Switching between AP mode to wireless client mode and back is complicated and can lead to connectivity issues. This guide walks though several ways to import data into your Crumb Share account and how to recover if your device becomes 'stuck' in WiFi client mode.

## Connecting to the RPi-Tracker
By default the RPi-Tracker will be configured as a WiFi access point. The hotspot will have the name (SSID) of `Pi_AP` with a password of `raspberry`. You can connect a cell phone, tablet, or computer to it just as you would any other WiFi hotspot. 

Once connected, open a web browser on your device and navigate to this URL: `http://192.168.42.1`

The RPi-Tracker will serve the User Interface as a page within the browser. You can now configure your device settings, download log files, and monitor the debug window to ensure the device is working normally. When connected, you won't have any internet access as the the RPi-Tracker is acting as a router, but does not have any internet connectivity. 

![RPi-Tracker User Interface Tabs](http://crumbshare.net/images/rpi-tracker-tabs.JPG)

The user interface is composed of four tabs: *Log Files*, *Settings*, *WiFi*, and *Debug*. The *Log Files* tab allows you to download the log files the RPi-Tracker stored on its local disk. The *Settings* tab allows you to configure the various device settings. The *WiFi* tab allows you to control the devices WiFi settings. The *Debug* tab displays the devices debug log. This tab is refreshed every 10 seconds and displays the last 50 lines of the devices debug log. If you have trouble with your device, this is the first place to check for error messages.

# Manually Uploading Files
The best way to ensure the RPi's WiFi never gets 'stuck' is to leave it in AP mode, manually download your log files from the device, and then manually upload those files to your Crumb Share account. You can always fall back to this method if the RPi has trouble connecting to your local WiFi hotspot. 

## Downloading log files from the RPi-Tracker
With the RPi-Tracker WiFi configured for AP mode, open the user interface in your browser. The *Log Files* tab allows you to manually download your log files. All data for each calendar date is stored in a separate file. Select the date you wish to download and choose the *GeoJSON Point with Timestamp* format option. Finally, click the *Download* button to download the log file.

![RPi-Tracker UI - Log Files Tab](http://crumbshare.net/images/rpi-tracker-UI-log-files.JPG)

## Uploading Log Files to Crumb Share
With the *GeoJSON Point with Timestamp* file downloaded to your computer or phone, log into [your Crumb Share account](http://crumbshare.net/createaccount). Navigate to the *Data Files* view. Click on the *Upload Log File* button in order to upload your log file. Once uploaded, the file will appear in your *Data File Library*.

![Crumb Share Data Library](http://crumbshare.net/images/crumbshare-manual-upload.JPG)

## Managing data files
All of the daily data files uploaded to your Crumb Share account are listed in the *Data File Library*. Clicking on the date link for a log file will bring up a Google Map and overlay the data stored in that log file. This provides a quick, easy way to view the data stored in each daily log file.

You can also download log files in various file formats or delete log files you no longer want.

## Exporting Log File to Google Maps
Weather or not you choose to use the Crumb Share service, it's possible to upload your breadcrumb trails to Google Maps using their [create map feature](https://www.google.com/maps/d/mp?hl=en&authuser=0&state=create). Google Maps works with KML format data files. You can download log files in *KML Line String* format from your Crumb Share *Data Library* or directly from the RPi-Tracker device.


# Configuring the WiFi Internet Connection
The *WiFi* tab on the RPi-Tracker user interface contains then controls to configure your device to connect to the internet via a local WiFi hotspot. Once the device switches from AP mode to WiFi client mode, you will no longer be able to connect to it directly. The RPi-Tracker will be assigned an IP address by the wireless router, just as a cell phone or computer would.

![RPi-Tracker WiFi Configuration](http://crumbshare.net/images/rpi-tracker-UI-wifi-client.JPG)

## WARNING: Technical Knowledge Required
You will need to be able to retrieve the IP address from the router in order to communicate with the RPi-Tracker. The exact method for retrieving the IP address assigned to the RPi-Tracker is slightly different for each router manufacturer. [This guide](http://www.howtogeek.com/233952/how-to-find-your-routers-ip-address-on-any-computer-smartphone-or-tablet/) shows how to find the IP address of your router, in order to access the routers web-based setup page. [This guide](http://www.howtogeek.com/168379/10-useful-options-you-can-configure-in-your-routers-web-interface/) shows how to access the router's web-based setup page and use it to find the IP address assigned to the RPi-Tracker.

If your device has trouble connecting to the WiFi router, it will get stuck in WiFi client mode. You'll need to switch it back to AP mode using one of the methods listed below.

## Configuring WiFi Client Mode
In the *WiFi* tab, click on the *WiFi Client Settings* panel to expand it. You will need three piece of information to successfully connect the RPi-Tracker to a WiFi router:

1. The name of the WiFi hotspot (the SSID).

2. The password (the PSK).

3. The encryption type (usually WPA-PSK)

Keep in mind that capital and lower space characters are treated differently. The RPi-Tracker will remember the WiFi settings. If you need to make changes, select the WiFi hotspot name from the *Saved Settings* drop down box.

After filling out the information, check the *Wireless Client* checkbox to switch the RPi-Tracker into WiFi client mode. Finally, click the *Save Settings* button to save your changes and reboot the device. 

Once the RPi-Tracker reboots, it will attempt to connect to the wireless router. You can access the RPi-Tracker user interace by opening a web browser and navigating to `http://<your ip>`, where `<your ip>` represents the IP address assigned to the RPi-Tracker by the wirless router.

This is the most complicated part of settings up your RPi-Tracker. Once you have successfully setup your device, you will be able to seemlessly switch between AP and WiFi client modes by checking the appropriate checkbox in the *WiFi* tab and clicking the *Save Settings* button.


## Synchronizing with Crumb Share
With the RPi-Tracker in WiFi client mode, with access to the internet, navigate to the user interface page in your web browser. Open the *Settings* tab. Fill in the *User ID* text box with the User ID that was emailed to you after [signing up for a Crumb Share account](http://crumbshare.net/createaccount). If this is the first time you have added your User ID, you'll need to first click the *Save Settings* button, which will reboot the device. 

Once set up correctly with the User ID, click the *Sync Files* button and the RPi-Tracker will go to work synchronizing with the Crumb Share server. A status window will appear, allowing you to track progress as the device synchronizes. This can take several minutes. A *Sync Complete* message will be displayed when done.


# Switching Back to AP Mode
The simplest way to switch the RPi-Tracker back into AP mode is to check the *Access Point* checkbox in the *WiFi* tab, then click the *Save Settings* button to reboot the device. Once the RPi-Tracker moves out of range of its WiFi hotspot, you'll lose the ability to communicate with it. For this reason, it's generally best to leave the device in AP mode unless synchronizing with Crumb Share, then switch it back to AP mode when synchronization is complete. 

When in the field, it's best to check the *Debug* tab in the user interface page to ensure the device is logging data correctly, before setting out on your adventure. 

This section lists the different ways to get the RPi-Tracker back into AP mode if using the user interface is not an option.

## Reset by Power Cycling
After switching the RPi-Tracker into WiFi client mode, a power cycle counter is created. When accessing the user interface you will be presented with a message as to weather you'd like to permanently keep the WiFi settings. If the device is rebooted three times without pressing the 'OK' button on this message, the original AP settings will be restored. 

This makes a convenient way to get the RPi-Tracker back into AP mode. Simply apply power, give the device about 30 seconds to boot up, then disconnect power. Do this three times and the device will go back into AP mode. This is the easiest way to recover if the device gets stuck in WiFi client mode and fails to connect to the WiFi router.

![](http://crumbshare.net/images/rpi-tracker-wifi-confirmation.JPG)

## Reset by Jumper
A simple jumper placed between GPIO pin 21 and the ground pin can be used to reset the device into AP mode on boot up. These are the last two pins on the GPIO header. By enabling the *AP Mode via Jumper* feature, you can switch your RPi-Tracker back into AP mode with factory-default settings. 

To enable this feature, some additional setup needs to be performed. The instructions below are also listed in the [gpio Readme](https://github.com/christroutner/RPi-Tracker/tree/master/gpio).

To enable this feature, do the following:

1. Copy the file `gpio/rpi-tracker.dtb` to the `/boot/overlays` directory

2. Add this line to the file `/boot/config.txt`:
`device_tree_overlay=overlays/rpi-tracker.dtb`

3. To test the GPIO, run the file `gpio/readGPIO21.js` with node. It will read the pin and display its value on the console. You can toggle the pin state by jumpering GPIO21 to the ground pin (right next to it).

4. Open the `assets/server_settings.json` file. Set the field `internalPullupConfigured` to "true". Remember to use quotes ("") around true.

The RPi will now boot into AP mode when the jumper connects GPIO pin 21 to ground.

This image illustrates where GPIO pin 21 is located:
![RPi GPIO Pin Map](http://crumbshare.net/images/pin-map.jpg)

If you [purchase your RPi-Tracker through the Crumb Share Store](http://store.crumbshare.com/crumb-share-device/), this feature will be setup and the device will come with a jumper attached to the GPIO pin header for you to use. If you don't have a jumper handy, it is possible (though not recommended) to temporarily jumper the pins during boot-up with the head of a flat-head screwdriver or any handy piece of metal.

## Reset with Monitor, Keyboard, and Mouse
If you have access to a monitor, keyboard, and mouse, it is possible to configure the WiFi using the graphical desktop as illustrated in [this guide](https://www.raspberrypi.org/documentation/configuration/wireless/). The Raspberry Pi has an HDMI port which will work with any HDMI capable monitor. [This mini keyboard with integrated touch pad](http://store.rpiovn.com/index.php/product/gear-head-usb-mini-smart-touch-touchpad-keyboard/) works well on the Raspberry Pi, but a regular USB keyboard and mouse will work as well. 










* Software configuration using the UI
  * Once connected to WiFi, will remember the correct settings.
  * Easy to switch back and forth once it's set up.
  * May get stuck during setup

# Methods for getting device back into AP mode (to try wifi setup again)
* Reboot three times to get back to AP mode
* Jumper for AP mode
* Monitor, keyboard, mouse

# Custom AP mode configuration
* Useful if you have than one device, 
* or near other wifi hotspots trying to broadcast on the same channel
