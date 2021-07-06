The CoLAB should be compatible with all kinds of AGV's, not all AGV's will have the same output voltage and not all will have a proper voltage regulation. The Raspberry Pi that is running inside the CoLAB needs a regulated 5V to work. For safety and ease of use a backup battery will also be added in the CoLAB case to let the CoLAB run even when the AGV's battery has run out of charge.
To accommodate for these requirements a Printed Circuit Board (PCB) was designed in the [previous CoLAB project](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki/CoLAB-Power-Distribution-Board).

![CoLAB V1 Power Board](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/raw/main/Wiki_Images/WhatsApp%20Image%202021-01-27%20at%2012.03.13.jpeg)


# The old design
This PCB consists of three main parts, a DC-DC step-down converter, a battery charger and a power selection IC. These three IC's will be combined to get a regulated 5V output with a battery backup.

### DC-DC step-down converter
AGV's vary in the voltage they provide for external devices, so this should be converted into a standard voltage that the CoLAB can work with, this concludes in 5V. Since most AGV's have either an output of 5, 12 or 24 volts, the input should be able to handle at least a range of 5-24V. For this feature, the [LM2596](https://github.com/fontysrobotics/DCRC/blob/main/Physical_System/PCB_design/Datasheets/lm2596.pdf) IC was chosen to step the voltage down to 5V and allows for a maximum of 3A, this IC has a feedback loop that allows for a self-adjusting output which should stay at 5V in this case. The figure below shows the schematic for this part of the PCB.

![DC-DC converter schematic](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/raw/main/Wiki_Images/picture1.PNG)

### Battery charger
In case the AGV turns off or the power connection to the CoLAB is broken, the CoLAB should still be active to let the rest know it can not receive tasks anymore. For this purpose, a backup battery is placed in the CoLAB, and this battery should, of course, be charged for it to be of any use. The batteries that are used are NiMH batteries, these batteries are widely available, easy and safe to use and have a high cycle count before they break down. For the charging of the batteries, another IC is placed on the PCB, the [LTC4060](https://github.com/fontysrobotics/DCRC/tree/main/Physical_System/PCB_design). This IC is designed to charge up to four NiMH batteries in series, which outputs 4.8V fully charged, which is around the same as the regulated voltage from the DC-DC converter, and therefore also suitable for the Raspberry Pi to use. The LTC4060 is an independent IC, which means it does not need an external microcontroller to function, it prevents over- and undervoltage. The schematic with which this IC is used can be seen below.

![LTC4060 Schematic](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/raw/main/Wiki_Images/picture2.PNG)

### Power selection
The CoLAB now has two different voltage sources available, to choose which will be chosen to power the Raspberry Pi, another IC is added to the PCB, the [LTC4415](https://github.com/fontysrobotics/DCRC/blob/main/Physical_System/PCB_design/Datasheets/4415fa.pdf). In normal circumstances, this IC will connect the AGV's power to its output, but when this voltage drops below ~4.5V it will switch its output to the Battery's power. This will make sure that even if the AGV's power disappears, the CoLAB will still be functional. The schematic of this IC is shown below.

![LTC4415 Schematic](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/raw/main/Wiki_Images/picture3.PNG)

All these previous IC's and their schematics have been combined into a single schematic that can be found below. This schematic was converted into a PCB for use in the CoLAB

![CoLAB V2 Power Board preview](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2_PCB_Schematic.png)

Since not all the IC were available for the simulation software used (MultiSim), the full PCB could not be simulated. 

# New design

This PCB was a lot bigger than it needed to be and also not easy to work with, this since the copper is only on a single side of the board which means that some components need to be soldered in an unpleasant/unwanted way to make it work.

To solve these problems an all-new PCB design was made which was smaller, two-sided and could be made professionally. But the schematic was not changed from the previous design, partly so the existing components were not going to waste and partly due to time constraints.

![CoLAB V2 Power Board Schematic](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2_PCB.png)

Before sending the new design to be made, the old design was tested for functionality. The assumption was made the old design worked, the partial simulation that was made showed no problems and the [CoLAB GitHub page](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB) does not mention anything about the functionality. When testing something was wrong, the first IC on the PCB (LM2596) does not function as it should, it does not output a regulated 5V but instead outputs around 1.2V, which results in the other IC's not turning on. The reasoning behind this was unknown at first but was found when doing some more research.

It turns out that the DC converter ordered by a prior group was not the 5V version as was said in the documentation, it was the adjustable version. This adjustable version gives out a 1.2V when no other components are added, to get other output voltages more external resistors should be added. In most appliances, one of these resistors is a variable resistor so the output can be easily changed, but in the case of the CoLAB that is not needed and a set of resistors will be chosen according to a voltage divider which will deliver 1.2V on the feedback pin when 5V is on the output like in the picture below where R11 is 1k Ohm and R12 of 300 Ohm, this voltage divider gives around 1.2V at the feedback pin when the output is 5V.

![DC Converter with Votlage Divider](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2_PCB_DC_Converter_VoltageDivider.png)

After this change was made to the schematic, a new PCB design was made to include these extra resistors. This new design has the same mounting holes as the previous version so the SolidWorks design of the CoLAB did not need any changes. A ground plane was added on both sides, the outputs for the fans were put together and the design looks cleaner/less chaotic. Both the newest schematic and the PCB design can be seen below.

![CoLAB V2.2 Power Board schematic](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2.2_PCB_Schematic.png)
![CoLAB V2.2 Power Board preview](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2.2_PCB.png) 

This PCB is ready to be made and the Gerber files that most manufacturers need are in the [Physical_system/PCB_design folder](https://github.com/fontysrobotics/DCRC/tree/main/Physical_System/PCB_design), ordering can be done via for example [JLCPCB](https://jlcpcb.com/), here it's cheap, fast and relatively good quality.
