### **Setting a ControlMode at Runtime**

KUKA provides withing its APIs some Control Mode Models to control the manipulator in an impedance fashion, namely **JointImpedanceControlMode** and **CartesianImpedanceControlMode**.    
You might want to read more on this on KUKA manuals.     

We allow configuration of these control modes via C++/Python code using a ROS Service as an interface.    
You can read more about **ROS Service** [here](http://wiki.ros.org/Services), the basic concept is that they allow a request /reply communication paradigm.    
We will then send requests to the KUKA control to modify the current control mode and receive back a positive or negative answer about its success in doing so.     

> WARNING : Playing in the realm of force manipulation might be dangerous, especially when in contact with humans. You need to take particular care of the settings you are going to use with this control modes. Remember that they will react as **YOU** command, and **YOU** are prone to error as any human being. A good idea is to not apply big changes in the control mode at once, but rather gradually, else you may cause sudden and rapid motions of the manipulator that will try to keep up with the commanded behaviour. Once again, read the KUKA manuals.

#### **C++**

In our [**auxiliary repository for educational purpose**](https://github.com/SalvoVirga/iiwa_tool), we have yet another stupid example on how to call the ROS Service to set at runtime the desired control mode.    
[Here](https://github.com/SalvoVirga/iiwa_tool/blob/master/iiwa_tool_examples/src/setting_control_mode.cpp) you can find the full example, next we will have a look only at the main calls.     

First, we create the needed object to use the ROS Service defined in the iiwa_msgs package as **ConfigureSmartServo**.    

```c++
  ros::ServiceClient client = nh.serviceClient<iiwa_msgs::ConfigureSmartServo>("/iiwa/configuration/configureSmartServo");
  iiwa_msgs::ConfigureSmartServo config;
```

Then, we set the control mode for our needs.

```c++
// Setting Cartesian Impedance mode
      config.request.mode.mode = iiwa_msgs::SmartServoMode::CARTESIAN_IMPEDANCE;
      config.request.mode.relative_velocity = 0.05;
      config.request.mode.cartesian_stiffness.stiffness.x = 1000;
      config.request.mode.cartesian_stiffness.stiffness.y = 1000;
      config.request.mode.cartesian_stiffness.stiffness.z = 350;
      config.request.mode.cartesian_stiffness.stiffness.a = 400;
      config.request.mode.cartesian_stiffness.stiffness.b = 400;
      config.request.mode.cartesian_stiffness.stiffness.c = 400;
      
      config.request.mode.cartesian_damping.damping.x = 0.7;
      config.request.mode.cartesian_damping.damping.y = 0.7;
      config.request.mode.cartesian_damping.damping.z = 0.7;
      config.request.mode.cartesian_damping.damping.a = 0.7;
      config.request.mode.cartesian_damping.damping.b = 0.7;
      config.request.mode.cartesian_damping.damping.c = 0.7;
      
//       For Joint Impedance control it would be :
//       config.request.mode.mode = iiwa_msgs::SmartServoMode::JOINT_IMPEDANCE;
//       config.request.mode.joint_stiffness.stiffness.a1 = ...;
//       config.request.mode.joint_stiffness.stiffness.a2 = ...;
//       config.request.mode.joint_stiffness.stiffness.a3 = ...;
//       config.request.mode.joint_stiffness.stiffness.a4 = ...;
//       config.request.mode.joint_stiffness.stiffness.a5 = ...;
//       config.request.mode.joint_stiffness.stiffness.a6 = ...;
//       config.request.mode.joint_stiffness.stiffness.a7 = ...;
//       
//       config.request.mode.joint_damping.damping.a1 = ...;
//       
//       config.request.mode.nullspace_stiffness = ...;
//       config.request.mode.nullspace_damping = ...;
```

And then we call the service and check for its result. 

```c++
if (client.call(config)) {
    if(!config.response.success)
        ROS_ERROR("Config failed, Java error: %s", config.response.error.c_str());
    else
        ROS_INFO("SmartServo Service successfully called.");
}
else {
    ROS_ERROR("Config failed - service could not be called - QUITTING NOW !");
}
```
#### **Run the ROS Node**

Have a look at the other examples (e.g. [here](commandrobot##run-the-ros-node)) and at the final result for the launch file [here](https://github.com/SalvoVirga/iiwa_tool/blob/master/iiwa_tool_examples/launch/iiwa_tool_control_mode.launch).  