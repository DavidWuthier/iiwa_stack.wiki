### **Command the robot**

[**ROSSmartServo**](rossmartservo) subscribes for Cartesian or Joint commands these topic respectively :     
`/iiwa/command/CartesianPose`           
`/iiwa/command/JointPosition`     

Joint commands are sent using the JointPosition message defined in iiwa_msgs.   
While, Cartesian command are sent using the classic PoseStamped message defined in the [geometry_msgs package from ROS](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).

We will skip basic publishing from command line and focus on how what works from C++ code.

#### **C++**

From code we can simply create a **ROS Publisher** that publishes the required messages on those two topics.    
The code from [**ROSSmartServo**](rossmartservo) allows both Cartesian and Joint control and the transaction between the two is taken care of.     
That means that you can send some Cartesian commands and then switch to Joint commands when you need to, we take care of using the last type sent.    
In our [**auxiliary repository for educational purpose**](https://github.com/SalvoVirga/iiwa_tool), there is a very stupid example of a ROS Node that send Cartesian or Joint commands every 10 seconds, executing a small translation back and forth.      
[**HERE**](https://github.com/SalvoVirga/iiwa_tool/blob/master/iiwa_tool_examples/src/command_robot.cpp) you have the full code.   
**Remember that is just an example.**    
> WARNING : If you execute that code and start ROSSmartServo the robot **WILL MOVE**. You probably **DON'T** want that, as it will perform useless translation without taking care of joint limits, robot vicinity with surroundings and so.

Here we just cover the most important parts.    
There are two **ROS Subscribers** for both current Joint and Cartesian position of the robot and it tool tip,  
```c++
ros::Subscriber sub_joint_position = nh.subscribe("/iiwa/state/JointPosition", 1, jointPositionCallback);
ros::Subscriber sub_cartesian_position = nh.subscribe("/iiwa/state/CartesianPose", 1, cartesianPositionCallback);
```
and two **ROS Publishers** for Joint and Cartesian commands. 
```c++
ros::Publisher pub_cartesian_command = nh.advertise<geometry_msgs::PoseStamped>("/iiwa/command/CartesianPose", 1);
ros::Publisher pub_joint_command = nh.advertise<iiwa_msgs::JointPosition>("/iiwa/command/JointPosition", 1);
```
Yes, we inverted the order to make you stay focus!    
Now, you just need to build the **PoseStamped** or **JointPosition** message you want to send to the robot and publish it with the respective **ROS Publisher**.    
This is just an example, so we will send useless commands.     
In reality, you might want to compute some meaningful poses in space that you want to reach or some joint configuration that represent something useful for you, that it up to you.   

Once you have your message ready you can publish it like this : 
```c++
if (use_cartesian_command) {
      
    // Here we set the new commanded cartesian position, we just move the tool TCP 10 centemeters down and back up, every 20 seconds.
    command_cartesian_position = current_cartesian_position;
    command_cartesian_position.pose.position.z -= direction * 0.10;
      
    pub_cartesian_command.publish(command_cartesian_position); // Command position is published and executed by the robot (if the robot can achieve that position)
      
}
else {
    command_joint_position = current_joint_position;
    command_joint_position.position.a4 -= direction * 0.0872665; // Adding/Subtracting 5 degrees (in radians) to the 4th joint

    pub_joint_command.publish(command_joint_position); // Command position is published and executed by the robot (if the joint limit is not exceeded)
}
```

Again, **THIS IS JUST AN EXAMPLE**, and those commands are not meaningful.

### **Run the ROS Node**

Same as for the [previous example](readrobotstate).    
This ROS Node can be compiled as any other ROS Node, just properly add its source file to the CMakeLists file, like [**HERE**](https://github.com/SalvoVirga/iiwa_tool/blob/master/iiwa_tool_examples/CMakeLists.txt).    

Compile and source the workspace, then you can call (in our case):    
`rosrun iiwa_tool_examples command_robot`   
 
However, this needs a **roscore** running and the **robot description** to be loaded beforehand.     
Something smarter, is to create a launch file that loads the robot description and runs the ROS node at once.    
Plus you could add some ROS parameters used by this (and other) ROS node.    
Launch files are very useful and you might want to have a look at their ROS documentation if you are new to ROS.       
An example is available [**HERE**](https://github.com/SalvoVirga/iiwa_tool/blob/master/iiwa_tool_examples/launch/iiwa_tool_command.launch).    
There we define some parameters like toolName, cartesian_position_topic, command_cartesian_position_topic, that are used at runtime by the ROS Node.

```xml
<arg name="cartesian_position_topic" default="/iiwa/state/CartesianPose"/>
<arg name="command_cartesian_position_topic" default="/iiwa/command/JointPosition"/>
```
We also define the tool we are going to use :

```xml
<param name="/iiwa/toolName" type="string" value="$(arg tool_name)"

```

**This is really important**, as we explain [**HERE**](attachtool#selecting-a-tool) setting up a tool configuration both on the URDF and on Sunrise Workbench allow you to command the robot referring to the tool tip for Cartesian commands.    
In this case, Cartesian command will be published and the Java code will attempt to move the frame *tool_link_ee_kuka* to that position, given that being previously defined in Sunrise Workbench.   
If no tool is selected, the flange frame will be used instead.     

We also load the robot description and start the robot state publisher :

```xml
<param name="/iiwa/publishJointStates" type="boolean" value="true" />

<include ns="iiwa" file="$(find iiwa_tool_moveit)/launch/planning_context.launch">
  <arg name="load_robot_description" value="true"/>
</include>

<node ns="iiwa" name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"
  respawn="false" output="screen" />
```

We then start the ROS Node we just wrote and compiled, with the parameters just defined : 

```xml
<node ns="iiwa" name="CommandRobot" pkg="iiwa_tool_examples" type="command_robot" respawn="false" output="screen">
  <param name="joint_position_topic" value="$(arg joint_position_topic)"/>
  <param name="cartesian_position_topic" value="$(arg cartesian_position_topic)"/>
  <param name="command_cartesian_position_topic" value="$(arg command_cartesian_position_topic)"/>
  <param name="command_joint_position_topic" value="$(arg command_joint_position_topic)"/>
  <param name="use_cartesian_command" value="$(arg use_cartesian_command)"/>
  <param name="ros_rate" value="$(arg ros_rate)"/>
</node>
```

And finally, we run the RViZ visualization tool with some configuration, to show what we want to see :
```xml
<node ns="iiwa" name="$(anon rviz)" pkg="rviz" type="rviz" respawn="true" 
  args="-d $(find iiwa_tool_examples)/launch/iiwa_tool.rviz" output="screen" />
```

We can just run this launch file and have everything running at once :    
`roslaunch iiwa_tool_examples iiwa_tool_command.launch`

Note : In this example we use the _planning_context.launch_ file inside the _iiwa_tool_moveit_ package, that would be missing if you didn't create a MoveIt! package for your URDF (see [here](https://github.com/SalvoVirga/iiwa_stack/wiki/createmoveit)). You could also just call the _upload_ launch file inside _iiwa_tool_description_ to load the robot_description, but RViz is going to miss the robot semantic description, long story short : that _planning_contest.launch_ is convenient.