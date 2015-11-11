## HOME

This wiki aims to give all the information needed to use and extend the ROS packages for the KUKA IIWA LWR.

:exclamation: **WORK IN PROGRESS** :exclamation:

### Setup

You can use a real KUKA IIWA robot connected via its KONI Ethernet port to a machine that runs ROS.      
These modules supply an interface between a ROS instance running on an external machine (ROSCORE side) and ROS nodes running on a Sunrise Application on the IIWA (CABINET side).     
Therefore, you need to setup ROS both on the ROSCORE side and the CABINET side.    
   
[Roscore side](roscore_setup)      
[Cabinet side](cabinet_setup)

### Usage

Here you can have an overview on how to use the code both on the ROSCORE side (C++) and on the CABINET side (Java).      
The code itself should be (hopefully) documented to allow an easy understanding and usage.

[Usage of C++ code](usage_roscore)    
[Usage of Java code](usage_cabinet)

### ROS Messages
[List of available messages](iiwa_messages#list-of-available-messages)   
[How to create new messages](iiwa_messages#how-to-create-new-messages)

### FAQs / Troubleshooting   

### Contacts
Salvatore Virga : salvo.virga@tum.de

[1]: https://bitbucket.org/khansari/iiwa/wiki/Home

