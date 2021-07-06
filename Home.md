Welcome to the wiki of the Decentralized Cross Robot Control, also known as DCRC!

This wiki will explain everything about the DCRC project for others to look back to in the future. Some parts of this wiki will link to other Github repositories and some parts might quote other repositories this way the most important information will be in a single repository and therefore be clearer.

This project started out as two separate projects that were to be combined and implemented into a prototype. These two projects were the [Cross Robot Localization With UWB CoLAB](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki) and the [Blackboard Based Distributed FleetManager](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki)

The cross robot localization was mainly focused around the CoLAB, the universal device that did the localization. This device uses [UWB tags] to determine two positions of the robot, with those positions the middle position and the orientation can be calculated and used for other applications.

The Blackboard Based Distributed Fleetmanager is, as the name suggests, a decentralized fleetmanager, it manages a fleet of robots from a decentralized computer which is one of the AGVsin the fleet. 

These two projects merged could in theory manage any brand of AGV fleet, but of course, these projects must be merged together so they work flawlessly together, this is the main objective for this current project.

# Wiki contents

This wiki will explain the most important parts of the prior projects to prevent having to switch between repositories all the time, other than that, new information will be added and explained.

* **References** - These pages will give important information about the prior projects to reduce the need to switch to them.
* **Safety** - These pages will explain the new safety features that have been added.
* **CoLAB V2 Information** - These pages will explain the improved parts of the new CoLAB V2 and why it was changed.
* **Ultra Wide Band** - These pages will give more information about the Ultra Wide Band (UWB) tags and anchors and the tests that have been performed with them.
* **Software** - These pages will give an insight into the software that was changed and/or written in this project.
* **Vehicle Information** - This section will give information about the vehicles that were used in this project and the ones available for future testing


For testing purposes a small holonomic vehicle was used, these vehicles are very easy to work with and the driving code is self-written as well, this makes problem-solving easier and problems that might come with more professional AGVs will be avoided in this prototyping fase.