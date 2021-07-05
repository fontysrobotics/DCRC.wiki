This page will describe how the holonomic is build, mechanically an electric.

![](https://github.com/fontysrobotics/DCRC/blob/Pictures/Hollonomic%20car.jpeg)

The base of the car is a standard DCRC plate from the holonomic project 2021. on this babe multiple components are mounted with 3D printed parts. these parts can be found here: https://github.com/fontysrobotics/DCRC/tree/Physical_System/Solidworks_Parts. These parts are able to directs connect to the base with m3 bolts, Like in picture above. 

The following parts need to be ordered or picked out of stock:
- (1x) Raspberry PI 4 
- (4x) JGB37 520 DC12V RPM330 motor
- (2x) L296M motor controller
- (1x) 12v battery pack
- (1x) Switch
- (2x) QSKJ DC-DC Step-down Buck Converter 2A - 5V met USB
- (1x) Male T plug
- (2x) Ultra wideband tag
- (1x) Dupont 20x2 jumper connector
- (2x) Dupont 6x1 jumper connector
- (2x) USB to USB-C
- (2x) USB to Micro-USB
- (1x) Lidar with USB cable(Optional)
- Cables

*The rest of the parts are part of  the CoLAB and can be found at: https://github.com/fontysrobotics/DCRC/wiki/CoLAB-V2-Housing

For the electric connections the following schematic is made:
https://github.com/fontysrobotics/DCRC/tree/Physical_System/Electric_schematics
![electric schematic holonomic vehicle](https://github.com/fontysrobotics/DCRC/blob/Pictures/Hollonomic%20electric%20setup.jpg)
The Tags are powered by USB coming from the CoLAB, the USB to Micro-USB cables. 
The PI and CoLAB Will be powered by the buck converters, the USB to USB-C cables.



