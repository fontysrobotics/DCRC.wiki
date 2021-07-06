For this project each robot needed two raspberry pi's, this had to do with the different ROS distro's and is further explained in the ROS bridge wiki.
The network was setup on Wi-Fi, that way it would be easier to add devices and assing a static ip adress to them, which is convenient for programming.

## Network setup
For the network the following setup was used:  
![Network setup robots](https://github.com/fontysrobotics/DCRC/blob/27359334bb2fc11be5961943f7eccb0a0e095e74/Network%20setup%20robots.png)

This picture shows a few of the messages which are used by the blackboard and other packages just to make clear how a task is executed, the full program uses more messages and topics than described here.

As seen in the picture above the blackboard, which is in this case on a laptop, needs to have a connection to the CoLAB Pi's on the robots. The CoLAB Pi's receive their own location from the UWB tags connected via USB. For other features, like recognizing other robots while driving, all the robots need each others location, that is why each robot sends out their location over the network. The RobotPi controlls the movement of the robot, to be able to drive the RobotPi needs the location of the robot, which is why the CoLAB Pi also sends the location of the robot to the RobotPi over Wi-Fi. 

![Blackboard GUI](https://github.com/fontysrobotics/DCRC/blob/e9d1c142427ad06a04e9cee2f5d670ecafd707b4/ROS1%20blackboard.png)

The GUI of the blackboard will be running on the laptop, this GUI can be seen in the picture above.

When a task is added on the blackboard, it is send out over the 'newTask' topic as a TaskMsg via Wi-Fi. The TaskMsg is a custom ROS 1 message which contains the details of a task. All robots receive this message on the CoLAB Pi, which calculates a taskcost and sends this back over the 'taskCost' topic as a TaskCost message, which is also a custom ROS 1 message. The blackboard then assigns the task to a robot and updates this in the TaskMsg and sends it out again, but this time over the 'taskAssign' topic.

If a task is assigned to a robot, it takes the goal out of the TaskMsg and sends this to the RobotPi over the 'executeTask' topic. The RobotPi should brigde this topic to ROS 2 and execute the task using ROS 2, which is talked more about in the ROS bridge wiki. The CoLAB Pi keeps track of the task being executed and when it is done, the CoLAB Pi updates the blackboard.

## SSH
A lot of the communication for the blackboard is handled via the ROS master, which is running on the laptop with the blackboard instance. This makes the sending out topics from the laptop to de Raspberry Pi run really smoothly. The communication the other way around did not work that good for some reason, this was fixed using the Paramiko library for Python. This library allows to use SSH in Python scripts, with SSH an connection between devices can be established as if you are opening a terminal from another device. To publish topics on another device using SSH first ROS needs to be sourced and then the ROS publish command needs to be executed. The full SSH command that is send could look like this:

> "source /opt/ros/melodic/setup.bash && source ~/ros2_bridge_custom_interfaces/ros1ws/devel/setup.bash && rostopic pub robotPose 
> geometry_msgs/PoseStamped  '{header: {seq: 0, stamp: {secs: 0, nsecs: 0}, frame_id: '1'}, pose: {position: {x: 1.0, y: 1.0, z: 0.0}, orientation: {x: 
> 0.0, y: 0.0, z: 0.0, w: 0.0}}'"

This topic would be used to send out the location of the robot over SSH.