## HOME

This wiki aims to give all the information needed to use and extend the ROS packages for the KUKA IIWA LWR.

It is aimed to readers familiar with both ROS and KUKA's Sunrise Workbench and Robotics API. Please refer to their respective documentation if not done yet.

:exclamation: **WORK IN PROGRESS** :exclamation:
##### Please excuse typos...

### Setup

You can use a real KUKA IIWA robot connected via its KONI Ethernet port to a machine that runs ROS.        
:exclamation: **The KONI Ethernet port is NOT the one used to sync Sunrise projects to the Cabinet with Sunrise Workbench. It's locate on the left and it should be labeled with a sticker saying "KONI". I will add a picture soon** :exclamation:
      
These modules supply an interface between a ROS instance running on an external machine (ROSCORE side) and ROS nodes running on a Sunrise Application on the IIWA (CABINET side).     
Therefore, you need to setup ROS both on the ROSCORE side and the CABINET side.    
   
[Roscore side](roscore_setup)      
[Cabinet side](cabinet_setup)

### Features and Usage

This section will describe in depth the ROS packages and how to use them.

[iiwa_control](iiwa_control)          
[iiwa_description](iiwa_description)      
[iiwa_gazebo](iiwa_gazebo)      
[iiwa_hw](iiwa_hw)         
[iiwa_moveit](iiwa_moveit)      
[iiwa_msgs](iiwa_msgs)       
[iiwa_ros](iiwa_ros)       
[iiwa_ros_java](iiwa_ros_java)     

### FAQs / Troubleshooting   
TODO

### Contacts
Salvatore Virga : salvo.virga@tum.de  
Marco Esposito : marco.esposito@tum.de

[1]: https://bitbucket.org/khansari/iiwa/wiki/Home
