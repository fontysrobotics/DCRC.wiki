In this part of the wiki how the blackboard works is further explained, information about how to set up the blackboard can be found here:
https://github.com/fontysrobotics/DCRC/wiki/Blackboard-Based-Distributed-Fleet-Manager

# Blackboard
In nature you often see hive behaviour, for instance in bee hives or ant colonies. A big system with many parts working together flawlessly. This gave the idea for the blackboard based distributed fleet manager from this github repository: https://github.com/fontysrobotics/Blackboard_based_distributed_fleet_manager This project the blackboard software was used to integrate in holonomic vehicles which use UWB tags for localisation. 

![Blackboard GUI](https://github.com/fontysrobotics/DCRC/blob/e9d1c142427ad06a04e9cee2f5d670ecafd707b4/ROS1%20blackboard.png)

The blackboard is based on ROS 1 Melodic, and consists of multiple parts: the blackboardinstance, robotinstance, simulation environment and the communication between those parts. The blackboardinstance consists of a GUI, which can be seen in the picture above, and can be used to create different tasks for the robot, the tasks are communicated to the robots via topics. The robotinstances receive the tasks and calculate a taskcost, taking into account their current battery, distance to drive and if the robot is currently doing another tasks. The taskcost is sent back to the blackboard, also via topics. The blackboard waits untill it has received all the taskcosts from the robots and then assigns the task to the robot with the lowest taskcost. 

The simulation environment works with the ros packages Gazebo and Rviz, the simulation can be used to test the blackboard. The original goal for this project was to create real robots on which the blackboard could run. But unfortunately this was never accomplished due to problems with the ROS bridge and the network configuration.