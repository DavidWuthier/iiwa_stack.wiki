### **Set up your Sunrise Project**

1. Create a Sunrise project, or load an existing one from the controller (do not create a new RoboticApplication)
2. Open the StationSetup.cat file
3. Select the _Software_ tab
4. Enable the Servo Motion packages, this is how that page should look like :
![station][stationsetup]
5. Save and apply changes

Now you will need to add `iiwa_stack` (more precisely the content of `iiwa_ros_java`) to the Sunrise project.

You could either:

- Copy iiwa_ros_java into the Sunrise Project: (changes will not be seen by git)

    1. Copy the content of _iiwa\_stack_/_iiwa\_ros\_java_/_src_ inside the _src_ folder.
    1. Copy the folder _iiwa\_stack_/_iiwa\_ros\_java_/_ROSJavaLib_ into the root of the project.
    1. Inside Sunrise Workbench select all the files inside _ROSJavaLib_, right click and choose _Build Path_ -> Add to Build Path...

- Create symlinks to iiwa_ros_java: (changes will be tracked by git!)

    1. Run the command prompt as an administrator (press windows key->type cmd->right click->run as an administrator).
    1. type `cd \path\to\sunrise\project`
    1. type `mklink /D ROSJavaLib ..\relative\path\to\iiwa_stack\iiwa_ros_java\ROSJavaLib`
    1. type `cd src`
    1. type `mklink /D de ..\relative\path\to\iiwa_stack\iiwa_ros_java\src\de`
    1. Inside Sunrise Workbench select all the files inside _ROSJavaLib_, right click and choose _Build Path_ -> Add to Build Path...

❗ __IMPORTANT__ ❗   
6. Have you already set your __Safety Configuration__? If not, you should! [**HERE**](https://github.com/SalvoVirga/iiwa_stack/wiki/safetyconf) we show how we set up ours.         
7. Be sure the right __master_ip__ is set in the _config.txt_ file. See below.

#### **Configuration File**

From release 1.7.x, we introduced a **configuration file** that allows to easily set some parameters.   
In the  __Java__ project you just created, you should have a **config.txt** file.     

There you can set : 
- robot_name: name of your robot, by default *iiwa*. Read more about this [HERE](namingrobot);
- master_ip: IP of the **ROSCORE** machine you just set [HERE](roscore_setup), for example *160.69.69.100*;
- master_port: port for ROS communication, also set [HERE](roscore_setup), by default is *11311*;
- ntp_with_host: turns on/off the ntptimeprovider from ROSJava to sync the two machines. The default value is false, note that you need an NTP provider on the external machine if you want to set it to true.

Once you properly fill this file, **everything is ready**. There should be no red sign or problem found by the IDE.
If this is a new project? Then you first need to _Install_ it (_Station Setup_ -> _Installation_) and then synchronize it.

[stationsetup]: https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/stationsetup.png
[projectview]: https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/projectview.png
[addlibraries]: https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/addlibraries.png