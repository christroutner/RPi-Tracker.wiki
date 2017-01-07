![RPi-Tracker](http://crumbshare.net/images/rpi-tracker.jpg)

The RPi-Tracker software combines a Raspberry Pi and [BU-353 USB GPS](http://store.rpiovn.com/index.php/product/globalsat-bu-353-s4-usb-gps-receiver-black/) to create a simple tracking device. This can run as a stand-alone tracking device that produces log files in GeoJSON, GPX, and KML formats. It can also automatically sync with the [Crumb Share](http://crumbshare.com/) service for easy uploading and sharing of track data. The RPi-Tracker was developed in conjunction with Crumb Share in order to make it easy for travelers to share their adventures.

# Overview
The RPi-Tracker software is designed to make the Raspberry Pi mimic a wireless hotpot or [Access Point](https://en.wikipedia.org/wiki/Wireless_access_point) (**AP**). This allows the RPi to communicate directly with a cell phone, notebook, or laptop. The user interface is a webpage served by the RPi. Simply connect to the RPi as you would to any wireless hotspot and bring up this URL in your browser: `http://192.168.42.1`

The RPi-Tracker can be used as a stand-alone tracking device, but it was designed to work with [Crumb Share](http://crumbshare.com/). Files can be uploaded to [your Crumb Share account](http://crumbshare.net/createaccount) manually or the device can sync up automatically. In order to sync automatically, the tracker needs to connect to the internet. The easiest way to do that is to switch the RPi's WiFi behaving from access point (AP) mode back into a normal wireless client mode. 

Switching between AP mode to wireless client mode and back is complicated and can lead to connectivity issues. This guide walks though several ways to import data into your Crumb Share account and how to recover if your device becomes 'stuck' in WiFi client mode.

# Manually Uploading Files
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
