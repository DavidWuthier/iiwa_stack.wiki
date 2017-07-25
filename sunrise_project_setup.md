### **Set up your Sunrise Project**

1. Create a Sunrise project, or load an existing one from the controller (do not create a new RoboticApplication)
2. Open the StationSetup.cat file
3. Select the _Software_ tab
4. Enable the Servo Motion packages, this is how that page should look like :
![station][stationsetup]
5. Save and apply changes
6. Browse to the location of the folder _iiwa\_stack_/_iiwa\_ros\_java_/_src_ and copy its content (the folder _de_)
7. Select the folder _src_ of the Sunrise Project in Sunrise Workbench and paste what you just copied
8. Browse to the location of the folder _iiwa\_stack_/_iiwa\_ros\_java_ and copy the folder _ROSJavaLib_
9. Select the Sunrise Project in Sunrise Workbench and paste what you just copied.
10. In your project, you should now see this :  
![project][projectview]
11. Inside Sunrise Workbench select all the files inside _ROSJavaLib_, right click and choose _Build Path_ -> Add to Build Path...
![libraries][addlibraries]    
❗ __IMPORTANT__ ❗   
12. Have you already set your __Safety Configuration__? If not, you should! [**HERE**](https://github.com/SalvoVirga/iiwa_stack/wiki/safetyconf) we show how we set up ours.
13. Be sure the right __master_ip__ is set in the _config.txt_ file. See below.

#### **Configuration File**

From release 1.7.x, we introduced a **configuration file** that allows to easily set some parameters.   
In the  __Java__ project you just created, you should have a **config.txt** file.     

There you can set : 
- robot_name: name of your robot, by default *iiwa*. Read more about this [HERE](namingrobot);
- master_ip: IP of the **ROSCORE** machine you just set [HERE](roscore_setup), for example *160.69.69.100*;
- master_port: port for ROS communication, also set [HERE](roscore_setup), by default is *11311*;
- ntp_with_host: turns on/off the ntptimeprovider from ROSJava to sync the two machines. The default value is false, note that you need an ntp provider on the external machine if you want to set it to true.

Once you properly fill this file, **everything is ready**. There should be no red sign or problem found by the IDE.
If this is a new project? Then you first need to _Install_ it (_Station Setup_ -> _Installation_) and then synchronise it.

#### **Note for Developers**
With this setup extending the Java side of __iiwa_stack__ is not optimal, we just copied everything out of the git directory so every change was done in Sunrise Workbench won't be seen.     
A better idea would be to make an additional Java Project that uses the Java code as external source, the ROSJavaLib and the KUKAJavaLib files as external libraries (_Configure Build Path..._-> _Source_->_Link Source_ and _Libraries_->_Add External JARs_, respectively), including then this Java Project into the Sunrise Project(_Configure Build Path..._->_Projects_->_Add_).  
    
This way the source code will be only linked to the project but still physically in the git folder, **unfortunately, this seems to generate a good set of senseless and not really informative errors from Sunrise Workbench when trying to synchronize the project**, therefore we have to live like this for the moment :(

[stationsetup]: https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/stationsetup.png
[projectview]: https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/projectview.png
[addlibraries]: https://github.com/SalvoVirga/iiwa_stack/blob/wiki/img/addlibraries.png