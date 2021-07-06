The obstacle avoidance feature was created in order to recognize if there is going to be a crash between two robots and prevent it. Because this goal is too broad, the scope was set as follows:
	Two robots are facing each other and going in each other’s direction along the X axis.



The goal of the test case is to detect an obstacle via the lidar and compare the lidar data to the colab list of AGVs, which contains the distance to each AGV and the angle to each of them. So each robot has that list and knows the distance to all the other and the angle to all the other. By comparing that to the lidar we know if what is in front of us is actually a robot and which exact robot it is. When the robots “see” that there is another robot in front of them they stop and compare their tasks’ priorities. The robot with the higher priority waits and the one with the lower gets a new goal to move along the Y axis so it can get out of the way. After the robot with the lower priority task gets out of the way the other robot continues on its path and the robot with the lower priority is given back its original goal and it continues on its way. In this way we prevent a crash and have a system for managing robot coordination.

The way the feature works is that the robots are subscribed to their Lidar and get the data of their surroundings. Because the test case was defined as the two robots facing each other, in the Lidar callback method ther is a check if the distance to the nearest object at the 0th angle is less than 50 centimeters, meaning that we check for an obstacle in front of the robot that is nearer than half a meter. Once we find such an obstacle, the robot has to define if the obstacle in front of it is another robot and that is done by getting the list of AGVs from the colab localization software via TCP and filtering those, which are in radius of 0.5 meters. After that the robot checks if the robots that are in this radius are within a 5 degrees range of the front of the robot to filter the list further. If there is a robot in that satisfies those two conditions then the conclusion is that the obstacle in front is a robot. In order to prevent a crash the robots uses the emergency stop to pause its task and stop in place. After that the robot gets the priority of the task of the robot in front of it and its own task priority, which is done with the help of topics. The information about the priorities comes from the blackboard and if the robot has a greater priority than the one in front of it, it waits for a while. If the robot has a lower priority than the one in front of it then it is given a new temporary goal to move along the Y axis in order to make space for the other robot to pass. After it has reached the temporary goal then the robot is given again its original goal and it continues on its path and in that way both robots have avoided a crash. The sequence diagram can be seen below:
 







