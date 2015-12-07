### Cabinet setup

A good part of this page is take from [Khansari's wiki][1]. In case that one will go down one day, here it is.

First of all, the Cabinet of an IIWA robot has multiple ethernet ports, from here after, we are gonna make use of the KONI interface.

The KONI interface is by default owned by the Real Time OS on the Cabinet, and available basically only for FRI.     
To use it, we need to change the configuration of the Cabinet itself.    

> WARNING: Follow these instructions at your own risk. KUKA doesn't provide these instructions, but it's rather a home-brew solution. It may cause problems to your hardware (even if so far none is known).

#### Change the configuration of the KONI interface      

1. **Log in into the Cabinet.**         
There are at least 3 methods to have access to the Cabinet...but you won't find any of them here...

2. **Shutdown KRC**     
It is the green icon in the system tray.     

3. **Open a terminal and type**        
`C:\KUKA\Hardware\Manager\KUKAHardwareManager.exe -assign OptionNIC -os WIN`    
This will assign the KONI interface to Windows.

4. **Install the windows driver**    
You can find it in **C:\KUKA\Hardware\Drivers\**.        
Sometimes you will find there two folders for different Ethernet controllers, check within the Device Manager which one you need.

5. **Reboot and open the Network and Sharing Center**   
Change the settings (IP address) of the just installed Ethernet adapter, so that they match the network settings on the ROSCORE side.

You're ready to go, connect an Ethernet cable between the KONI interface and the Ethernet adapter on the ROSCORE side.

**NOTE:**    
Due to this alteration, other applications using the KONI Ethernet Port of the Cabinet won't work anymore.    
For example, any application using the native KUKA's FRI library won't be functioning, as it uses the same Ethernet Port for communication.     
To revert the change execute:   
`C:\KUKA\Hardware\Manager\KUKAHardwareManager.exe -assign OptionNIC -os RTOS`    
this will assign back the KONI interface to the Real Time OS.

#### Set up your Sunrise Project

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

Everything is ready to work now!

[1]: https://bitbucket.org/khansari/iiwa/wiki/Home
