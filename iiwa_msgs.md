#### List of iiwa_msgs

The current iiwa_msgs module contains the following ROS messages :

**CartesianPosition** - a ROS PointStamped message, representing the coordinates X,Y,Z of a Frame.

**CartesianRotation** - a 3x3 Matrix (in the form of a 9 elements vector), representing the rotation of a Frame.

**CartesianVelocity** (*) - a 3x3 Matrix (in the form of a 9 elements vector), representing the velocity of a Frame.

**CartesianWrench** - a ROS WrenchStamped message, representing the linear and angular force components on a Frame.

**JointPosition** - a 7 elements vector, representing the joint angles of the IIWA robot in radians.

**JointStiffness** - a 7 elements vector, representing the joint stiffness of the IIWA robot.

**JointTorque** - a 7 elements vector, representing the torque on the individual joints of the IIWA robot.

**JointVelocity** (*) - a 7 elements vector, representing the velocity of the individual joints of the IIWA robot.

All the messages include an ROS Header message that can contain a timestamp, a sequence number and a frame identificator. Stamped messages in ROS naturally come equipped with an Header.

(*) Note that the RoboticsAPI from KUKA currently don't implement a Velocity control schema, you should implement that yourself on Sunrise Worksbench.


#### How to create new messages

The modules in this repo use the same messages on the ROSCORE side and the CABINET side, but while the first uses a standard ROS version, the second uses ROS Java.    
Therefore, we need to build the messages for both versions.  

##### **Standard ROS**

This is straightforward, add a new *msg* file in the *iiwa_msgs* module, add the message to the CMakeLists file and build the module. Just as is usually done in ROS.

##### **ROS Java**

We are still going to use the same modules from the standard ROS version, but adding a ROS Java build.         
**Because for reasons**, the simple tutorial presented [here][1], seems not generating our custom messages (in my case, it generates an empty .jar file) and so does the indigo branch of ROS Java.      
So, for the moment, we have to use the following to generate the ROS Java messages.        

Create another workspace and clone the message generator for ROS Hydro Java :         
`git clone https://github.com/rosjava/rosjava_messages.git -b hydro`

open the package.xml just cloned in src and add the line         
**< build_depend>iiwa_msgs</ build_depend>**

    REMINDER : source the main workspace with the iiwa_msgs package

build the workspace        

`catkin build`      

you will find the create jar file in       

*src/iiwa_msgs/build/libs/*
 
You can copy this file into the ROSJavaLib folder on your Sunrise project.       
You might doing this using JAVA 1.7, so be sure to select the same compiler within Sunrise Workbench (Window->Preferences->Java->Compiler).

    NOTE : you might build this jar file on top of a new version of its dependencies, so make sure you also copy the jar files of them (i.e. geometry_msgs, std_msgs).

[1]: http://wiki.ros.org/rosjava/Tutorials/indigo/RosJava%20Message%20Artifacts