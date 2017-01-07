![RPi-Tracker](http://crumbshare.net/images/rpi-tracker.jpg)

The RPi-Tracker software combines a Raspberry Pi and [BU-353 USB GPS](http://store.rpiovn.com/index.php/product/globalsat-bu-353-s4-usb-gps-receiver-black/) to create a simple tracking device. This can run as a stand-alone tracking device that produces log files in GeoJSON, GPX, and KML formats. It can also automatically sync with the [Crumb Share](http://crumbshare.com/) service for easy uploading and sharing of track data. The RPi-Tracker was developed in conjunction with Crumb Share in order to make it easy for travelers to share their adventures.

# Overview
* Designed to act like a WiFi hotspot to interact directly with a smartphone or computer
  * Useful for checking the debug log, retrieving data files, etc.
		
* RPi-Tracker can be used stand alone, but is designed to work with Crumb Share
  * Files can be uploaded to Crumb Share server manually or automatically. 
  * Automatic upload requires connecting the device to a WiFi hotspot.

# How to manually upload log files
* Downloading log files from the RPi-Tracker
* Uploading to Crumb Share
* Managing data files

# Methods for Configuring WiFi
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
