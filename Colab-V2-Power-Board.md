The CoLAB should be compatible with all kinds of AGV's, not all AGV's will have the same output voltage and not all will have a proper voltage regulation. The Raspberry Pi that is running inside the CoLAB needs a regulated 5V to work. For safety and ease of use a backup battery will also be added in the CoLAB case to let the CoLAB run even when the AGV's battery has run out of charge.
To accommodate for these requirements a Printed Circuit Board (PCB) was designed in the [previous CoLAB project](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki/CoLAB-Power-Distribution-Board).

![CoLAB V1 Power Board](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/raw/main/Wiki_Images/WhatsApp%20Image%202021-01-27%20at%2012.03.13.jpeg)

![CoLAB V2 Power Board preview](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2_PCB_Schematic.png)

This PCB was a lot bigger than it needed to be and also not easy to work with, this since the copper is only on a single side of the board which means that some components need to be soldered in an unpleasant/unwanted way to make it work.

To solve these problems an all-new PCB design was made which was smaller, two-sided and could be made professionally. But the schematic was not changed from the previous design, partly so the existing components were not going to waste and partly due to time constraints.

![CoLAB V2 Power Board Schematic](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2_PCB.png)

Before sending the new design to be made, the old design was tested for functionality. The assumption was made the old design worked, the partial simulation that was made showed no problems and the [CoLAB GitHub page](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB) does not mention anything about the functionality. When testing something was wrong, the first IC on the PCB (LM2596) does not function as it should, it does not output a regulated 5V but instead outputs around 1.2V, which results in the other IC's not turning on. The reasoning behind this is unknown but is being researched.
