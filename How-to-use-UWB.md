Dit schrijft `Joost` morgen

# Setting up new tags and anchors
Setting up the UWB tags is fairly easy, but there are several catches that can cause difficulty. The documentation on these tags is very clear but sometimes hard to find, for that reason some of the important information and setup guides will be shared on this page.

# Setting up a network with preconfigured tags and anchors
The tags and anchors that are currently in use for this project are already configured, which means that very little work has to be done to get them to send out a location.

First, the android app should be downloaded and installed, this app can be found as an .APK file on the bottom of the [product page](https://www.decawave.com/product/dwm1001-development-board/), it will be named "Apk file for Android". This file should be downloaded and run on an android smartphone, the next steps will take place in this application.

As soon as a tag is turned on via battery or via a micro-USB cable, the lights should start to blink. The android application can now be opened, if the tags are recognized by the software the screen should look something like the figure below. If even after some loading time this is not the case, new firmware should be flashed on the tag, this is explained further down on this page.

![UWB Tag Unassigned devices](https://github.com/fontysrobotics/DCRC/blob/Pictures/UWB_Tag_Setup.jpeg) 

These tags should be the ones that were just turned on, if one of these tags is clicked, a pop-up should come up with the option to make a new network, if a network already exists the option to choose the existing network will also be there and it should look like the figure below.

![Setting up a network](https://github.com/fontysrobotics/DCRC/blob/Pictures/UWB_Tag_Setup2.jpeg)

When the new network has been selected the screen should look something like this.

![Example set up network](https://github.com/fontysrobotics/DCRC/blob/Pictures/UWB_Tag_Setup3.jpeg)

If the network has been set up with all the needed tags, the tags can be configured to remain tags or become anchors, to do this, click on one of the pens next to one of the tags in the network, here the tags can be configured. 

![Tag configuration screen](https://github.com/fontysrobotics/DCRC/blob/Pictures/UWB_Tag_Setup4.jpeg)

On this screen, a lot can be configured of the tags. 
At the "NODE TYPE" the options are "tag" and "anchor", as the names say, you can choose for the device to be a tag or an anchor. 

At "NETWORK", also as the name suggests, the network in which the devices are can be changed. 

At "UWB", the status of the tag can be chosen, for most of the time it will be active, but it can also be set to off when the tag is not needed in the network but still required to be powered on.

At "NORMAL UPDATE RATE", the update rate of the device can be changed, this update rate means the frequency at which the device updates its location when moving.

At "STATIONARY UPDATE RATE", the update rate can also be changed but then for moments where the device is not moving, this can be used to save energy or to keep the readings more constant when the device will not move for longer amounts of time.

The name of the device can also be changed at the top of the screen, this name will then also show up in the network list so the devices are easily recognizable.

For the network to give out positions, anchors are needed, these anchors will send out signals to the tags and count the time it takes for it to send a signal back, with this time the distance to the tag can be calculated. As long as there are at least three anchors in a network, these distances can be converted to a 3-dimensional position, this is explained a lot more in detail at [the Github repository for the CoLAB](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki/UWB-Device).

But of course, these anchors also need some setting up to do their job. As soon as the node type of a device is changed to an anchor, the configuration screen changes and should look something like the figure below.

![Anchor configuration screen](https://github.com/fontysrobotics/DCRC/blob/Pictures/UWB_Tag_Setup5.jpeg)

There always has to be one initiator in a network, this device does not have any special requirements but it initiates the positioning, as the name already suggested.

Other than that, the exact position of the tags has to be put in under the X, Y and Z that can be seen in the figure above. from these positions the position of the tags will be calculated, this means that the error in these inputs will result in wrong data at the end of the tags.

The network of UWB tags and anchors is now ready to go, on the [Software UWB](https://github.com/fontysrobotics/DCRC/wiki/Software-UWB) page more will be explained about how to use the tags in python. 

[This video](https://www.youtube.com/watch?v=hI8EaU5nOmI&t=11s) is also a nice guide on how to set up a network

# Getting new firmware on a device
Flashing a new firmware version on a device is a little bit trickier than setting up a network, it is also not very difficult but a good guide can be difficult to find.

Luckily the current team has already found this [guide](https://www.decawave.com/wp-content/uploads/2019/01/DWM1001-Firmware-User-Guide-2.1.pdf), a lot about the used devices can be found here. 

This guide together with a whole lot of other information can be downloaded [here](https://www.decawave.com/1001-license/), a .ZIP file will start downloading with the firmware and all needed information in it, but keep in mind, this file is 1.8GB.

If the .ZIP is unpacked, it will consists of a lot of other folders, under which the android app, some legal documentation and most importantly for us right now, info about the DWM1001, if navigated into the "DWM1001" folder a folder with which is named "Factory_FIrmware_Image" appears, remember this location, it will be needed for flashing the firmware later on.

In the [user guide](https://www.decawave.com/wp-content/uploads/2019/01/DWM1001-Firmware-User-Guide-2.1.pdf), chapter 3.2.2 mentions some software that might be needed, to flash the firmware on a device we will need the "Segger J-Flash Lite" which can be downloaded via the URL in the user guide.
If that software is installed, open J-Flash Light (make sure it says "Light"), when J-Flash Light is opened the user guide explains how to flash new firmware very detailed in chapter 3.3.

The device should now have new firmware and when turned on should turn up in the unassigned devices list, if that is not the case something else has gone wrong in the device and the same user guide as before should be able to help with that.