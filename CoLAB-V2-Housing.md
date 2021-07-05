In the prior cross robot localization with UWB, CoLAB project a [housing for the CoLAB](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki/CoLAB-Housing) was designed, this design was functional but had multiple points for improvements.

The first thing that was noticed by the new team was the amount of empty space in the design, this space was unnecessary and only made the CoLAB more difficult to fit on a small AGV. 
The Raspberry Pi inside the CoLAB did not fit without a few small modifications to the output ports of the CoLAB. There were also some places to tie cables to but these were all in positions that the cables of the CoLAB itself could not reach because of where they needed to go in or out.
The mounting screws on the side to mount the CoLAB to an AGV were not that useful in most cases since the AGVs that are used do not have universal mounting holes. 
The last big improvement that could be made was related to the fans, in the original CoLAB both fans were blowing air into the housing but the air had no way of exiting the housing, meaning the air would only be circulated inside the CoLAB and because of that the components will not be cooled as efficiently as is possible.

To combat these problems, a new CoLAB housing was designed with these main points in mind, this new housing was called the CoLAB V2 and is shown below

![CoLAB V2 Housing](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2_Housing.JPG)

Here the housing was shrunk down by a few centimetres, the PCB was also redesigned to also be a lot smaller, information about this can be found in [CoLABV V2 Power Board](https://github.com/fontysrobotics/DCRC/wiki/Colab-V2-Power-Board). The fans can still be placed in a configuration to only blow air inside of only blow air out, but one is meant to be sucking air in and the other to blow the hot air back out, this happens as far as possible away from each other to get as much cool and new air as possible. 
The mounting holes were fully removed since they were not very useful at this moment in time, they can be added fairly easy in the same kind of configuration as in the previous design. The current group has taken the mounting holes of the Raspberry Pi and drilled them through the bottom to attach the CoLAB to the [Holonomic Vehicle](), this way the CoLAB was firmly on the vehicle and also easier to take apart after between tests.

# Detailed explaination
