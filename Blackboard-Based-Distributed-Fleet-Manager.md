## Setting up Ubuntu
### Laptop
The blackboard was developed with ROS 1 Melodic (Python 2.7), the latest version of Ubuntu which supports Melodic is 18.04. So to run an instance of the blackboard on a laptop the laptop needs to run Ubuntu Bionic Beaver (18.04). For this project a bootable external SSD with Ubuntu Bionic Beaver was made with this tutorial: 
https://www.zachpfeffer.com/single-post/install-ubuntu-on-an-external-hard-drive 
Using a usb stick with an Ubuntu image that was created using this tutorial: 
https://www.zachpfeffer.com/single-post/Install-Ubuntu-1604-on-a-USB-Stick-from-Windows

To run the blackboard you'll need to have ROS 1 Melodic installed, this can be done using this tutorial: 
http://wiki.ros.org/melodic/Installation/Ubuntu
If you want to use the simulation environment with Gazebo you'll need the full installation. When installing it on a pi where you're not going to simulate the bare bones installation will be sufficient.
The blackboard uses the following additional ROS packages:
- urdf
- amcl
- xacro
- PyQt

Before building the workspace, you will need to change a few things in the environment.world file (in catkin_ws/src/simulation/simenv/worlds)
In line 63 and 76 you need to change the path to your own path to the files mentioned there. This is only needed when you are launching the simulation environment.

After building and sourcing the workspace, the blackboard can be launched using 'roslaunch bbinstance blackboard.launch'.
Note: You may need to change the .launch file, this was edited for testing.

### Raspberry Pi
For running ROS on the Raspberry Pi, Ubuntu server 18.04 was used with Xubuntu installed for developing.
This was done using this tutorial:
https://maker.pro/raspberry-pi/projects/install-ubuntu-18044-lts-on-your-raspberry-pi-board
When using FontysWPA the cloud-init YAML file should look like this:

> network:
>     version: 2
>     ethernets:
>         eth0:
>             optional: true
>             dhcp4: true
>     wifis:
>         wlan0:
>             optional: true
>             access-points:
>                 "FontysWPA":
>                     auth:
>                         key-management: eap
>                         identity: "your Fontys e-mail"
>                         password: "your Fontys password"
>             dhcp4: true

Sometimes the netplan commands did give some warnings/errors, but after rebooting there was most of the time a working internet connection.

ROS Melodic can be installed with the same tutorial mentioned above, on the Raspberry Pi I would recommend the bare bones installation.

### ROS 1 Bridge
To have communication between ROS 1 (Blackboard) and ROS 2 (CoLAB) the ROS bridge from this github repository was used:
https://github.com/ros2/ros1_bridge
For setting up the bridge this tutorial might come in handy:
https://github.com/lFatality/ros2_bridge_custom_interfaces
You could swap the ros1ws and ros2ws with the blackboard workspace and the CoLAB workspace, make sure to edit the source files accordingly.
The bridge needs ROS 1 and ROS 2 installed, for the blackboard Melodic is needed so Ubuntu 18.04 is needed. The latest distros of ROS 2 (Foxy and Galactic) are not supported anymore on Ubuntu 18.04. So for the bridge ROS 2 Dashing was used, but Eloquent and other distros which came before could also be used but are not tested with the blackboard.




### Debugging and troubleshooting

If after installing Xubuntu the GUI does not start properly you can try this:

sudo apt install xserver-xorg-video-fbdev

ctrl+alt+f2 (open a new terminal)
startx

add to /boot/firmware/syscfg.txt (or usercfg.txt):
dtoverlay=vc4-fkms-v3d

