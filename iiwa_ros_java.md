You should have all the libraries and the source code needed in your Sunrise project.   
If not, see [[this|cabinet_setup]].

Most of the functionalities described here are used in the two provided Sunrise Applications : [ROSMonitor](https://github.com/SalvoVirga/iiwa_stack/blob/master/iiwa_ros_java/src/de/tum/in/camp/kuka/ros/ROSMonitor.java) and [ROSCommand](https://github.com/SalvoVirga/iiwa_stack/blob/master/iiwa_ros_java/src/de/tum/in/camp/kuka/ros/ROSCommand.java).     
They allow to monitor the status of the IIWA and to control the robot via SmartServo motions, respectively. They should also be (hopefully) well commented and easy to understand.

### ROSJavaLib

This folder contains all the libraries of the ROS Java implementation that we need to communicate with the ROSCODE side.     

The library contains all the core functionality of ROS Java and various ROS messages.     
Among them, *iiwa_msgs* is what we are going to use to monitor and control the IIWA Robot. It is generated on the ROSCORE Side with ROS Java, you can learn more about it on the [page about new message generation](iiwa_messages#how-to-create-new-messages).  

### Source Code

In the package *de.tum.in.camp.kuka.ros* you will find the main classes that are used in the Robotics Applications to send and receive *iiwa_msgs* to the ROSCODE Side.

#### ROS Java Usage

To create a ROS Node within ROS Java, you have to create :
- a *NodeConfiguration* object,   
- a *NodeMainExecutor* object,   
- an implementation of the abstract class *AbstractNodeMain*.

The *NodeConfiguration* is used to set all the proprieties of the ROS Node you want to create.      
The *NodeMainExecutor* makes the ROS Node run via its method *execute*.    

The abstract class *AbstractNodeMain* is used to implement ROS Subscribers and Publishers.    
For our needs, you can find a iiwaSubscriber and an iiwaPublisher class.

#### iiwaSubscriber

This class implements all the ROS subscribers for the *iiwa_msgs*.    
It will wait for incoming messages, all the new messages can be grabbed using the *get* methods for each *iiwa_msgs* type.      

Example :   
`sub.getCartesianPosition();`  

#### iiwaPublisher

This class implements all the ROS publisher for the *iiwa_msgs*.  
You can publish new messages with the *publish* method, after adding the individual message with the *set* methods.
    
Example :   
`pub.setCartesianPosition(myMessage);`    
`pub.publish();` 

The *publish* method will publish all the iiwa_msgs, either with messages set by the user or with default messages. But *only if a ROS Subscriber is waiting* for the individual message on the other side.   
e.g. if on the ROSCORE side you will create only a ROS Subscriber for the message type *CartesianPosition*, the *publish* method will only publish that type of message.

#### iiwaMessageGenerator

This is a useful class that helps you build *iiwa_msgs* messages, using the current robot status.    
It is what you want to use to create the message you will send to monitor the IIWA robot.   

Example : 
`iiwa_msgs.CartesianPosition buildCartesianPosition(LBR robot)`    
this will create a *Cartesian Position* message using the *robot* current status (it will use the cartesian position of its flange).   
Have a look at the class doc for more.