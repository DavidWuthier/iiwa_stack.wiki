### **Set up your Sunrise Project**

### **THIS WIKI PAGE APPLIES TO THE DEVELOPMENT BRANCH**

1. Create a Sunrise project, or load an existing one from the controller (do not create a new RoboticApplication)
2. Open the StationSetup.cat file
3. Select the _Software_ tab
4. Enable the "Smart Servo Motion Extension" package
5. Save and apply changes
6. Create another Java project to host our code
7. Right-click on the __Java__ project and choose _Build Path_ -> _Configure Build Path..._
8. Go to the _Source_ tab and click the _Link Source_ button
9. Browse to the location of the folder _iiwa\_stack_/_iiwa\_ros\_java_/_src_ to use it as linked folder location
10. Choose a folder name different than _src_
11. Do not choose any inclusion/exclusion pattern and finish
12. Go to the _Libraries_ tab and click the _Add External JARs..._ button
13. Add all of the JARs contained in the _iiwa\_stack_/_iiwa\_ros\_java_/_ROSJavaLib_ folder
14. Click the _Add External JARs..._ button
15. Add all of the JARs contained in the _Sunrise_ project's _KUKAJavaLib_ folder
16. Now right-click on the __Sunrise__ project and choose _Build Path_ -> _Configure Build Path..._
17. Go to the _Projects_ tab and click the _Add..._ button
18. Add the Java project as a dependent project

Your project is now ready to be uploaded to the controller. There should be no red sign or problem found by the IDE.

#### **Configuration File**

From release 1.7.x, we introduced a **configuration file** that allows to easily set some parameters.   
In the  __Java__ project you just created, you should have a **config.txt** file.     

There you can set : 
- robot_name : name of your robot, by default *iiwa*. Read more about this [TODO](TODO);
- master_ip : IP of the **ROSCORE** machine you just set [TODO](TODO), for example *160.69.69.100*;
- master_port : port for ROS communication, also set [TODO](TODO), by default is *11311*;
- ntp_with_host : turns on/off the ntptimeprovider from ROSJava to sync the two machines.

Once you properly fill this file, everything is ready.