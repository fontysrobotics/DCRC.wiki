As a base for this project, there were two previous projects that are build further and being implemented. One of these is the [Cross Robot Localization with UWB project](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki), here the original CoLAB was developed and tested.

![CoLAB Housing](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/raw/main/Wiki_Images/CoLAB%20Housing.png)

The code and physical designs of this project were analyzed, implemented and where needed, changed. The software changes will be explained in [CoLAB Software](), the physical system is divided into two parts; the [CoLAB V2 housing](https://github.com/fontysrobotics/DCRC/wiki/CoLAB-V2-Housing) and the [CoLAB V2 Power Board](https://github.com/fontysrobotics/DCRC/wiki/Colab-V2-Power-Board), these will explain the improvements that were added to the physical systems.

# Quoted from [Cross Robot Localization with UWB project](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki):

The main goal of the housing is to pack all the individual parts of the CoLAB controller in one case. This way the CoLAB is compact and easy to install. The housing is designed in SolidWorks 2019 student edition and can be found in the repository. The design was made in a way it can be easily 3D-printed. The STL files for 3D printing are also in the repository



Single board computer
The housing has a mounting place for a Raspberry Pi 4 Model B. The Raspberry Pi can be secured with four self-tapping screws. When the Raspberry is mounted, the four USB ports and the ethernet port can be accessed from the outside of the housing. The other ports and GPIO pins are accessible on the inside of the housing. More information about the single board computer can be found at CoLAB Controller



Power supply and charging PCB
The PCB for supplying power to the CoLAB is mounted on three supports. The PCB is secured with three self-tapping screws. The PCB is mounted upsidedown in the housing to keep more room for connecting to the ports of the Raspberry Pi. More information about the PCB can be found at CoLAB Charging PCB



Emergency batteries
The battery holder for the emergency batteries is mounted to the lid of the housing. This way the batteries will be mounted above the Raspberry Pi to use the space inside the housing more efficient.



LEDs
The housing has room for four 5mm LEDs on the side to indicate the status of the CoLAB. These LEDs are mounted with the help of 7mm LED holders. What these LEDs indicate can be customized.



Power switch
The housing has a rocker-style power switch on the side to control the power for the Raspberry pi.



Fans
The housing has a mounting place for two 30x30x10mm fans to keep the electronics cool. These fans are mounted with If less cooling power is needed, one or both fans can be replaced with partly open or completely closed covers.

Mounting holes
The housing has four mounting holes to mount the housing with M4 Socket head cap screws to an AGV.



Tag Holder
In order to measure the position of the AGV, the UWB devices must be placed on the AGV and set up as Tags. Based on the test results of the device, 2 tags will be used to find the orientation of the AGV as well as to find the position more accurately using a mid-point analysis. In order to attach the devices at the front and back of the AGV, holders specifically for the UWB devices had to be created. These had to mount modularly to the AGV and fit the UWB devices appropriately.

The same holder can be used to mount the anchors around the warehouse. However, it is important to note that a proper power source must be connected to each of them. The case does not include a battery holder. Having the power source will also decrease the time spent on changing the batteries once they die.

UWB device fitting
There are 3 important design features about the tag holder that take care of the fit of the UWB device. First, the holes for fitting the Decawave PCB. There are 3 holes, these bolt-on with an M3 screw. The second feature is the micro-USB port. This is cut out to make sure the plug fits. The last feature is the cut for the UWB chip. This is done to decrease interference as much as possible. This will provide a more accurate and stable reading.

These features are all illustrated in the figure below.



This is all covered with the top lid of the holder, which can easily be removed, to interact with the board when necessary.

Modular Mounting
To provide variable mounting options, the CoLAB device can be mounted with both a magnet and a Velcro strap. On the back of the tag holder, the mounting of the strap or magnet is possible in three places. This is illustrated on the figure below.



The three holes in the middle of the back allow perfect mounting positions using an m3 screw. (the Velcro should also be attached using a screw) The line of holes should be perpendicular to the ground when placed on the AGV for both back and front tag. The top (where the chip is mounted) of the UWB device should be facing up.