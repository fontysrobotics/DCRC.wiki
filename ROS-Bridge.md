The blackboard itself is developed in ROS 1 Melodic, the packages on the RobotPi are developed in ROS 2. Unfortunately these packages are not compatible out of the box, but with using a ROS bridge these packages can communicate with topics. This part of the wiki explains how the bridge works, to set up the bridge please see: https://github.com/fontysrobotics/DCRC/wiki/Blackboard-Based-Distributed-Fleet-Manager

![ROS bridge messages](https://github.com/fontysrobotics/DCRC/blob/e1436ec7385ab6900b659826a1bdf94bc4397c98/Ros%20bridge%20messages.png)

## Messages
To build the bridge both ROS 1 and ROS 2 need to be sourced, something what you would normally want to avoid. When the bridge is build and the package from the bridge itself is sourced it should recognize all the different types of messages it can bridge. In the picture above some of these types of messages can be seen. Marked in blue there is a custom ROS message TaskMsg. This message was put in the workspace of ROS 1 and the workspace of ROS 2 together with some mapping rules. Which is why the bridge recognized it as a message it could bridge.

The mapping rules should be used when the contents of a message differs in ROS 1 and ROS 2 and are in YAML format. 
Here are the mapping rules used for the TaskMsg:
````
-
  ros1_package_name: 'blackboard'
  ros1_message_name: 'TaskMsg'
  ros2_package_name: 'blackboard_interfaces'
  ros2_message_name: 'TaskMsg'

  fields_1_to_2:
    taskId: 'taskid'
    priority: 'priority'
    taskType: 'tasktype'
    payload: 'payload'
    taskState: 'taskstate'
    cost: 'cost'
    energyCost: 'energycost'
    robotId: 'robotid'
    pose: 'pose'
````

As can be seen the contents of the message are not different in ROS 1 and ROS 2, the biggest difference is that ROS 2 can not handle uppercase symbols in the name fields of the message. The data types are all the same.

## Roscore
ROS 1 works with a master, which can either be launched with roscore or when roslaunch is used to launch a package it automatically starts a roscore. The ROS_MASTER_URI needs to be set to the IP adress where the roscore is running, the bridge uses this variable to find the master. If the brigde can not find the roscore it will not work. Another important thing to note is that you should only have one roscore running in your network, multiple roscores can give unexpected behaviour.

At the end of the project the ROS bridge did not work across multiple devices. On the same device the bridge worked and could bridge the blackboard messages to ROS 2. But when set up across multiple devices (laptop running the blackboard instance, the CoLAB Pi running a robotinstance and the RobotPi running the ROS 2 program to control the robot (RobotPackage)) it did not work. The ROS bridge was set up on the RobotPi but could not connect to the CoLAB Pi. The problem probably lies in the network configuration, as in that the ROS master does not know which devices are connected, but there was not enough time to examine this and fix it.
