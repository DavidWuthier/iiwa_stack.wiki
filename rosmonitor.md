### **ROSMonitor**

### **THIS WIKI PAGE APPLIES TO THE DEVELOPMENT BRANCH**

This tiny **Robotic Application** does the following :    
 
1 - **It continuously streams the current state of the robot**       
It will publish the current information on the respective topics.   
      
- Cartesian Pose of robot (or tool) TCP on `/iiwa/state/CartesianPose`       
- Cartesian Wrench of robot (or tool) TCP on `/iiwa/state/CartesianWrench`      
- Position of the robot joints on `/iiwa/state/JointPosition`
- Torque values of the robot joints on `/iiwa/state/JointTorque`     
- Stiffness values of the robot joints on `/iiwa/state/JointStiffness`     
- Damping values of the robot joints on `/iiwa/state/JointDamping`      
- ROS's JointState of the robot on `/iiwa/state/JointState`

On the ROS C++/Python side, you can easily access to those information as any ROS topic.      
More on that [TODO](TODO).   

2 - **It allows to turn on/off Gravity Compensation mode**     
Gravity Compensation allows to manually move the robot joints freely, so you can do that and have a real time tracking of the robot position from the aforementioned information.      

> NOTE : Moving the robot manually while in Gravity Compensation **YOU MAY DAMAGE IT**, we particularly emphasize the **YOU** in that sentence, since the robot doesn't damage itself but it would be rather your misuse. We **DO NOT TAKE ANY RESPONSABILITY** in case of any damange. You specially need to take care you don't move the joints outer of their joint limits. It would be a good idea to setup a proper Safety Configuration to avoid that.

In this application, we introduce some **UserKey** in the **SmartPad** to allow to turn this feature on/off (more on **UserKey**s in KUKA manuals).    
This would be the view on the SmartPad when starting the application : 

<img src="https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/rosmonitor_1.jpg.jpg" width="640">
    
Touching the virtual button on the left-down side you will get this :    

<img src="https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/rosmonitor_1.jpg.jpg" width="640">

Now you can press on the **Gravcomp** button, then pressing the respective physical buttons on the left, you can turn on/off Gravity Compensation mode.