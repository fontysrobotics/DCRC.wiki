<img src="https://github.com/fontysrobotics/DCRC/blob/acae499fda3cf07f5a9074836741b6aee50dd868/Bionic_Beaver.svg" alt="Ubuntu Bionic Beaver logo" width="400" height="400">

## Setting up blackboard and ROS bridge

In this part of the wiki it will be explained how to set up a laptop and a Raspberry Pi to use the blackboard and/or the ROS bridge. All the tutorials and software versions that were used are linked. Also, the biggest problems and errors that were encountered are handled in the debugging and troubleshooting below.

### Laptop

The blackboard was developed with ROS 1 Melodic (Python 2.7), the latest version of Ubuntu which supports Melodic is 18, later versions of Ubuntu only support ROS distros from Noetic (Python 3) and later. So to run an instance of the blackboard on a laptop, it needs to run Ubuntu Bionic Beaver (18.04.5). For this project a bootable external SSD with Ubuntu Bionic Beaver was made with this tutorial: 
https://www.zachpfeffer.com/single-post/install-ubuntu-on-an-external-hard-drive, using a usb stick with an Ubuntu image that was created using this tutorial: 
https://www.zachpfeffer.com/single-post/Install-Ubuntu-1604-on-a-USB-Stick-from-Windows

The ubuntu 18.04.5 image was downloaded from here: https://releases.ubuntu.com/18.04.5/

These tutorials are for different Ubuntu versions, but if you download the right images for Ubuntu they also work for this project.

To run the blackboard you'll need to have ROS 1 Melodic installed, this can be done using this tutorial: 
http://wiki.ros.org/melodic/Installation/Ubuntu
If you want to use the simulation environment with Gazebo you'll need the full installation. When installing it on a pi on which you're not going to simulate, the bare bones installation will be sufficient.
The blackboard uses the following additional ROS packages, which need to be installed (depends on the installation type):
- urdf
- amcl
- xacro
- PyQt

Before building the workspace, you will need to change a few things in the environment.world file (in catkin_ws/src/simulation/simenv/worlds)
In line 63 and 76 you need to change the path to your own path to the files mentioned there. This is only needed when you are launching the simulation environment.

After building and sourcing the workspace, the blackboard can be launched using `roslaunch bbinstance blackboard.launch`. The simulation environment can be launched with `roslaunch simenv simenv.launch`.
Note: You may need to change the .launch file, this was edited for testing.

### Raspberry Pi
For running ROS on the Raspberry Pi, Ubuntu server 18.04.5 was used with Xubuntu installed for developing. While developing it is easier to have a GUI like Xubuntu, after developing when the Raspberry Pi's are fully implemented in the robot, a GUI would not be necessary anymore and Ubuntu server alone would be better because it uses less recources.
Ubuntu server with Xubuntu was installed using this tutorial:
https://maker.pro/raspberry-pi/projects/install-ubuntu-18044-lts-on-your-raspberry-pi-board

With an ubuntu image downloaded from here, make sure to check the Raspberry Pi model: https://cdimage.ubuntu.com/releases/18.04.5/release/

When using FontysWPA the cloud-init YAML file should look like this:

````
network:
    version: 2
    ethernets:
        eth0:
            optional: true
            dhcp4: true
    wifis:
        wlan0:
            optional: true
            access-points:
                "FontysWPA":
                    auth:
                        key-management: eap
                        identity: "your Fontys e-mail"
                        password: "your Fontys password"
            dhcp4: true
````
The FontysWPA actually uses the peap key-management with the MSCHAPV2 authentication protocol, but the configuration above works and adding the other key-management and authentication protocol break it.
Sometimes the netplan commands did give some warnings/errors, but after rebooting there always was a working internet connection.

ROS Melodic can be installed with the same tutorial mentioned above, on the Raspberry Pi I would recommend the bare bones installation.

### ROS 1 Bridge
To have communication between ROS 1 (Blackboard) and ROS 2 (CoLAB) the ROS bridge from this github repository was used:
https://github.com/ros2/ros1_bridge

While cloning from github make sure you're on the right branch for your ROS distro, so to clone use: `git clone -b ros_distro https://github.com/ros2/ros1_bridge.git` otherwise the bridge will not build.

For setting up the bridge this tutorial might come in handy:
https://github.com/lFatality/ros2_bridge_custom_interfaces

You could swap the ros1ws and ros2ws with the blackboard workspace and the CoLAB workspace, make sure to edit the source files accordingly.
The bridge needs ROS 1 and ROS 2 installed, for the blackboard Melodic is needed so Ubuntu 18.04 is needed. The latest distros of ROS 2 (Foxy and Galactic) are not supported anymore on Ubuntu 18.04. So for the bridge ROS 2 Dashing was used, but Eloquent and other distros which came before could also be used but are not tested with the blackboard. ROS 2 Dashing was installed using this tutorial: https://docs.ros.org/en/dashing/Installation/Ubuntu-Install-Debians.html

The bridge automatically bridges all the standard messages included in ROS 1 and 2, like geometry_msgs and std_msgs. For custom messages a custom ROS 2 package was created with the TaskMsg message. The bridge requires some mapping rules to know how the message should be bridged. Additional custom messages can be added the same way as the TaskMsg and is also explained in the ROS 1 bridge tutorial mentioned above.

A part of the result of this project is that the bridge worked with ROS 1 and ROS 2 running on the same system, unfortunately the bridge running across multiple systems never got to work. The communication was supposed to look like this:

> Laptop (blackboard instance) <==> CoLAB Raspberry Pi (Robotinstance) <==> RobotPi (ROS 2 RobotPackage)

The communication from the laptop to the CoLAB Pi worked great from the start, communication the other way around did not work that great. This was fixed using the Paramiko library for Python with which an ssh connection is established between the laptop and the CoLAB Pi.
The communication between the CoLAB Pi and the RobotPi also did not work but this part could not be fixed in the time for the project.
The idea was to have the ROS 1 bridge running on the RobotPi, which would receive ROS 1 topics and bridge them to ROS 2 so the RobotPackage software could use those topics. The bridge never got to receive those topics so could not bridge them. The problem probably lies in the network configuration with the ROS Master (which is the laptop), but unfortunately there was not enough time to look further into this. 

### Debugging and troubleshooting

If after installing Xubuntu the GUI does not start properly you can try this:

`sudo apt install xserver-xorg-video-fbdev`

`ctrl+alt+f2` (open a new terminal)

`startx`

add to /boot/firmware/syscfg.txt (or usercfg.txt):
dtoverlay=vc4-fkms-v3d


***


If you receive the following error while trying to build the bridge:

````
CMake Error at CMakeLists.txt:133 (find_package):
By not providing "Findlaunch_testing_ament_cmake.cmake" in
CMAKE_MODULE_PATH this project has asked CMake to find a package
configuration file provided by "launch_testing_ament_cmake", but CMake did
not find one.

Could not find a package configuration file provided by
"launch_testing_ament_cmake" with any of the following names:

   launch_testing_ament_cmakeConfig.cmake
   launch_testing_ament_cmake-config.cmake

 Add the installation prefix of "launch_testing_ament_cmake" to
 CMAKE_PREFIX_PATH or set "launch_testing_ament_cmake_DIR" to a directory
 containing one of the above files.  If "launch_testing_ament_cmake"
 provides a separate development package or SDK, be sure it has been
 installed.
````
You can try this to fix it: `sudo apt install ros-dashing-launch*`

