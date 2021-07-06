For this project each robot needed two raspberry pi's, this had to do with the different ROS distro's and is further explained in the ROS bridge wiki.
The network was setup on wifi, that way it would be easier to add devices and assing a static ip adress to them, which is convenient for programming.

For the network the following setup was used:  
![Network setup robots](https://github.com/fontysrobotics/DCRC/blob/Pictures/Network%20setup%20robots.png)

As seen in the picture above the blackboard, which is in this case on a laptop, needs to have a connection to the CoLAB Pi's on the robots. The CoLAB Pi's receive their own location from the