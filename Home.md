## HOME

This wiki aims to give all the information needed to use and extend the ROS packages for the KUKA IIWA LWR.

It is aimed to readers familiar with both ROS and KUKA's Sunrise Workbench and Robotics API. This wiki might briefly introduces some concepts from both frameworks, but it doesn't want to replace their original documentation. Therefore, please refer to their respective documentation if needed.

### **Overview**

The **KUKA LBR IIWA** redundant manipulator is programmed using the KUKA's Sunrise Workbench platform and its Java APIs.   
A **Sunrise project**, containing one of more **Robotic Application**, can be synchronized to the robot cabinet and executed from the **SmartPad**.    

Within this software package you will find **two** **Robotic Applications** that can be used with the robot.   
They establish a connection with an external machine connected via Ethernet to the robot cabinet using ROS.   
The external machine, having ROS installed, will be able to send and receive ROS messages to and from the aforementioned **Robotic Applications**.   
We make use of ROS messages already available in a mint ROS distribution as well as custom ones, made to work with the KUKA arm (*iiwa_msgs*).    
A user is then able to manipulate the messages received from the robot and to send new ones as commands to it, simply within C++ or python code, taking leverage of all the ROS functionalities.

In this wiki we will refer to the **ROSCORE** side for the external machine equipped with ROS and to the **SUNRISE** side for anything included in robot cabinet. The following image shows a schematic overview of the system architecture :

![system overview][overview]

### **Setup**

> IMPORTANT : A version of **Sunrise Workbench** with the **Sunrise.Connectivity** module is required to use this stack. Connectivity usually comes with odd version number of Sunrise : 1.5, 1.7 or 1.9 till now. If you don't have the Connectivity module, you might want ask KUKA for it.

> IMPORTANT : The naming convention for our releases is the following : **v-x.x.y**.   
With *x.x* being the KUKA Sunsire version that is supported and *y* a version number of our framework.   
e.g. v-1.7.5, work with Sunrise Workbench Connectivity 1.7 and not with 1.9.

First of all, you need to allow the comunication between **SUNRISE** and **ROSCORE** :    
[**SUNRISE**](cabinet_setup)     
[**ROSCORE**](roscore_setup)     

Then, synchronize our **Robotic Applications** on your robot :     
[**SUNRISE PROJECT**](sunrise_project_setup)

### **Safety Configuration**

:exclamation: SAFETY FIRST! :exclamation:   
An industrial robot is not a toy and **you may harm yourself** due to misuse. In general, it is a good practice to test your code in **T1** mode and have your hand close to the emergency stop. More on safety can be found in the manuals given out by KUKA, you should read them carefully before using the robot.     
Within a **Sunrise Project** is possible to set a **Safety Configuration** for the robot. This should be done properly, following the KUKA manuals and your needs.   
In industrial scenario a technician should be responsible for it.    

We are no industrial safety experts and we don't take any responsibility about the **Safety Configuration** you are going to use. What we can do, however, is to show you what we use and why. You could take our settings as a starting point, but we don't guarantee it is optimal for you. The file for the **Safety Configuration** varies along different versions of Sunrise OS, so we are not able to share the file itself.   

[**Our Safety Configuration**](safetyconf) 

### **Use with a real robot**

After the setup is done there should be (at least) two Robotics Applications installed on the robot.    

> Noted : These applications requires to have an instance of ROS running on the machine connected to the cabinet. That basically means running a *roscore* or a launch file with a rosnode on a terminal.

Here is what the applications allow to do once they are started from the robot's SmartPad :     
[**ROSMonitor**](rosmonitor)     
[**ROSSmartServo**](rossmartservo)    

Since it's quite unlikely for any user to want to control the robot without attaching any tool to it, we show now how to extend the **iiwa_stack** for that.    
You will have to create small **ROS packages** that make use of **iiwa_stack**.    
For educational purpose, we created an additional repository that simulate that. 

[**HERE**](https://github.com/SalvoVirga/iiwa_tool) you can find the exemplary packages.    
- **iiwa_tool_description** : shows how to define a URDF to work with a robot equipped with a tool.     
- **iiwa_tool_moveit** : shows how to use the URDF defined above with MoveIt!       
- **iiwa_tool_examples** : contains small and trivial examples on how to control the robot.       

Step-by-step, we will:      
[**Attach a tool to the robot - Create a new robot definition**](attachtool)     
[**Create a MoveIt! package with the new robot definition**](createmoveit) (Optional, but recommended.)

With that done, we will now show how to access the robot state and control it via **ROS Nodes** (C++/Python).   
That means having your code running on the **ROSCORE machine**, while **ROSMonitor** or **ROSSmartServo** are running on the **SmartPad**.       
We will only cover the common usage alongside **ROSSmartServo**, as **ROSMonitor** use is limited and it is already tackled in its wiki page. Remember that **ROSSmartServo** basically contains **ROSMonitor**, the functionalities of the second are also inside the first.           
Once you start **ROSSmartServo**, you probably want to :   
[**Read the robot state**](readrobotstate)      
[**Command the robot**](commandrobot)       
[**Command the robot using MoveIt!**](commandrobotmoveit)    
[**Setting a ControlMode at runtime**](controlmode)

Extra :     
[**Naming your robot**](namingrobot) - TODO     
[**Work with multiple robots**](multiplerobots) - TODO     
[**Add a new message to iiwa_msgs**](addmessage)

### **Simulation**

Simulation with Gazebo is works for both iiwa model using Position controllers.     
The inertia values in the URDF are not accurate.    
You can run :     
`roslaunch iiwa_gazebo.launch model:=[iiwa7|iiwa14]`         
to load the robot into Gazebo with an empty world, you can follow the includes in the launch file to modify that to your needs.
  
### **FAQs / Troubleshooting**

[**Which version of Sunrise.OS/Sunrise Workbench is supported?**](FAQ#which-version-of-sunriseossunrise-workbench-is-supported)        
[**I have Sunrise version x.x.x, can I downgrade to a previous version?**](FAQ#i-have-sunrise-version-xxx-can-i-downgrade-to-a-previous-version)         
[**Is Gravity Compensation mode supported?**](FAQ#is-gravity-compensation-mode-supported)       
[**Are the inertia values in the URDF accurate?**](FAQ#are-the-inertia-values-in-the-urdf-accurate)          
[**Launching roscore or a launch file nothing happens**](FAQ#launching-roscore-or-a-launch-file-nothing-happens)         
[**I can read the state of the robot, but it doesn't move when I send commands**](FAQ#i-can-read-the-state-of-the-robot-but-it-doesnt-move-when-i-send-commands)     
[**Other useful Robotic Applications that you might want to have on the robot**](FAQ#other-useful-robotic-applications-that-you-might-want-to-have-on-the-robot)      
...    

### **Contacts**
Salvatore Virga : [salvo.virga@tum.de][salvo_email]  
Marco Esposito : [marco.esposito@tum.de][marco_email]

[1]: https://bitbucket.org/khansari/iiwa/wiki/Home
[salvo_email]: salvo.virga@tum.de
[marco_email]: marco.esposito@tum.de
[overview]: https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/system_overview.jpg