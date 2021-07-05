In the prior cross robot localization with UWB, CoLAB project a [housing for the CoLAB](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki/CoLAB-Housing) was designed, this design was functional but had multiple points for improvements.

The first thing that was noticed by the new team was the amount of empty space in the design, this space was unnecessary and only made the CoLAB more difficult to fit on a small AGV. 
The Raspberry Pi inside the CoLAB did not fit without a few small modifications to the output ports of the CoLAB. There were also some places to tie cables to but these were all in positions that the cables of the CoLAB itself could not reach because of where they needed to go in or out.
The mounting screws on the side to mount the CoLAB to an AGV were not that useful in most cases since the AGVs that are used do not have universal mounting holes. 
The last big improvement that could be made was related to the fans, in the original CoLAB both fans were blowing air into the housing but the air had no way of exiting the housing, meaning the air would only be circulated inside the CoLAB and because of that the components will not be cooled as efficiently as is possible.

To combat these problems, a new CoLAB housing was designed with these main points in mind, this new housing was called the CoLAB V2 and is shown below

![CoLAB V2 Housing](https://github.com/fontysrobotics/DCRC/blob/Pictures/CoLAB_V2_Housing.JPG)

Here the housing was shrunk down by a few centimetres, the PCB was also redesigned to also be a lot smaller, information about this can be found in [CoLABV V2 Power Board](https://github.com/fontysrobotics/DCRC/wiki/Colab-V2-Power-Board). The fans can still be placed in a configuration to only blow air inside of only blow air out, but one is meant to be sucking air in and the other to blow the hot air back out, this happens as far as possible away from each other to get as much cool and new air as possible. 
The mounting holes were fully removed since they were not very useful at this moment in time, they can be added fairly easy in the same kind of configuration as in the previous design. The current group has taken the mounting holes of the Raspberry Pi and drilled them through the bottom to attach the CoLAB to the [Holonomic Vehicle](https://github.com/fontysrobotics/DCRC/wiki/Holonomic-Vehicle), this way the CoLAB was firmly on the vehicle and also easier to take apart after between tests.

# Detailed explanation

A more detailed explanation will be given for the design of the parts of CoLAB V2, which consists of the parts that can be seen below in the exploded SolidWorks render.

![CoLAB V2 Exploded View](https://github.com/fontysrobotics/DCRC/blob/Physical_System/Solidworks_Parts/Renders/render%20CoLAB%20exploded.JPG)

## Top Plate
The top plate of the CoLAB V2 was changed a few times before the team came to a final design. At first, the top plate was an actual plate with just "CoLAB 2.0" carved into the surface, but quickly the team also thought about the fact we need access to the GPIO pins of the Raspberry Pi for the motor drivers of the [Holonomic Vehicles](https://github.com/fontysrobotics/DCRC/wiki/Holonomic-Vehicle), which were added to comply with that requirement. Not only that but also a LED hole was made in the top plate, this LED is meant to signal to the user about certain states of the CoLAB, more about this is told in [Safety rules, LEDs and battery protection](https://github.com/fontysrobotics/DCRC/wiki/safety-rules,-LEDs-and-battery-protection).
A slot for a ribbon cable was also added for the possibility of connecting a camera or display in the future to the Raspberry Pi of the CoLAB V2. This version of the top plate can still be seen in the exploded view above but is not used on the current testing robots.

At some point further in the project, the conclusion was made that another Raspberry Pi was needed for the [Holonomic Vehicles](https://github.com/fontysrobotics/DCRC/wiki/Holonomic-Vehicle), which meant that another version of the top plate was designed to make place for this extra Raspberry Pi, it was placed to the side to not obstruct the other Pi's GPIO pins, the carved in text was also removed since it would be obstructed by the new Raspberry Pi anyway. The final version with all these additions can be seen in the render below.

![CoLAB V2 topplate](https://github.com/fontysrobotics/DCRC/blob/Physical_System/Solidworks_Parts/Renders/render%20topplate.JPG)

## PlaceHolder PCB
The PCB was not fully complete before the end of the project, which meant that we used a placeholder design for the PCB to make sure everything fits as it should. This placeholder PCB was not loaded with details but rather boxes and cylinders around where the actual components would be, for most components even a little bigger than the original components to make sure everything fit even if small errors in placement occurs.

## Raspberry Pi
The Raspberry Pi in the CoLAB is the brain of the operations, everything goes into or comes out of it. This also resulted in the Raspberry Pi being the literal centre of the CoLAB V2, so everything can easily be connected to it without using a lot of cables because those only make everything more confusing than it has to be.

## Fans
The fans are strategically placed to suck the air in at the one corner like seen in the render below.

![CoLAB V2 render front](https://github.com/fontysrobotics/DCRC/blob/Physical_System/Solidworks_Parts/Renders/render%20colab%20front.JPG)

And after that blow the air out on the opposite corner of the CoLAB like can be seen in the next render below.

![CoLAB V2 render back](https://github.com/fontysrobotics/DCRC/blob/Physical_System/Solidworks_Parts/Renders/render%20colab%20back.JPG)

Even more thought has gone into the placement of the fans together with the design for the CoLAB V2, the component that will probably be producing the most heat on the [PCB](https://github.com/fontysrobotics/DCRC/wiki/Colab-V2-Power-Board) has been moved as far away from the most heat-producing part of the Raspberry Pi, this way the air is not getting very hot in a single area, but only somewhat hot in multiple areas which improve the cooling efficiency. 

## Miscellaneous
There are some smaller parts on the CoLAB V2 that have a reason for being at certain points in the design but are not enough to have their own chapters, such as the power switch, the cable gland and the battery holder. The power switch and the cable gland have been strategically placed around the PCB, because the power input will come through the cable gland, into the power switch and then straight to the PCB where it will be converted into 5V for the Raspberry Pi and to charge the batteries, this way there is only a small length of cables needed which makes the CoLAB V2 more user friendly. 
The battery holder is placed with a bit of clearance from the top plate so cables can go in between it and not interfere with anything else going on with the Raspberry Pi and the PCB. Not only that but the orientation of the Battery is placed such that the cables are closest to the PCB while the PCB could still be placed right against it to reduce the needed space.

