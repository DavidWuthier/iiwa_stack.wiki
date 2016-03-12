### **ROSSmartServo**

This **Robotic Application** does the following :     
1 - **It continuously streams the current state of the robot**  (same as ROSMonitor)     
It will publish the current information on the respective topics.   
      
- Cartesian Pose of robot (or tool) TCP on `/iiwa/state/CartesianPose`       
- Cartesian Wrench of robot (or tool) TCP on `/iiwa/state/CartesianWrench`      
- Position of the robot joints on `/iiwa/state/JointPosition`
- Torque values of the robot joints on `/iiwa/state/JointTorque`     
- Stiffness values of the robot joints on `/iiwa/state/JointStiffness`     
- Damping values of the robot joints on `/iiwa/state/JointDamping`      
- ROS's JointState of the robot on `/iiwa/state/JointState`

On the ROS C++/Python side, you can easily access to those information as any ROS topic.      
More on that [here](readrobotstate).   

2 - **It allows to command the robot using a SmartServo motion**    
**SmartServo** motions are described in depth in the KUKA's manuals.    

From a user prospective, the application will wait for commands :
- in Cartesian space on `/iiwa/command/CartesianPose`       
- in Joint space on `/iiwa/command/JointPosition`    

That means that from the **ROSCORE** side, it's possible to directly send commands and the robot will move accordingly.   
It is also possible to seamlessly switch between Joint and Cartesian control, the robot will move using the last command type used.

On C++/Python this is done as described in :      
[Command the robot](commandrobot)         
[Command the robot using MoveIt!](commandrobotmoveit)      

> NOTE : Both state and command topics use *iiwa_msgs* as type of message. Cartesian commands can also be sent as geometry_msgs::Pose messages.

3 - **It allows to set the ControlMode at runtime**      
**SmartServo** motions have different **ControlModes**, more on those in the KUKA's manuals.    
They allow the robot to be controlled in a compliant fashion, by setting Cartesian or Joint stiffness/damping values.     
The following **ControlMode**s can be used :     
- CartesianImpedanceControlMode      
- JointImpedanceControlMode       
- CartesianSineImpedanceControlMode (i.e. it allows to apply a **constant force** at the TCP along a given Cartesian axis)    

You can find a description of those in the KUKA's manuals.   
[Here](controlmode) you can read on how these **ControlMode**s can be set at runtime from C++/Python code.