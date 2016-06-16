### Cabinet setup

A good part of this page is take from [Khansari's wiki][1]. In case that one will go down one day, here it is.

First of all, the Cabinet of an IIWA robot has multiple ethernet ports, from here after, we are gonna make use of the KONI interface.

> NOTE: The KONI Ethernet port is on the left side of the front panel of the cabinet. There should be a label on top of it.     

> NOTE: We plan to not use anymore the KONI interface like this in the near future, but rather use it only for FRI communication.

The KONI interface by default belongs to the Real Time OS on the Cabinet, and available basically only for FRI.     
To use it, we need to change the configuration of the Cabinet itself.    

> WARNING: Follow these instructions at your own risk. KUKA doesn't provide these instructions, but it's rather a home-brew solution. It may cause problems to your hardware (even if so far none is known).

#### Change the configuration of the KONI interface      

1. **Log in into the Cabinet.**         
There are different methods to have access to the cabinet. The best for this job is to connect the cabinet to external monitor, mouse and keyboard (USB and DVI ports on the bottom left) and start the cabinet without the SmartPad plugged in.   
The Windows7 Embedded should start up with the _KukaUser_ already logged in, in case not you could search for the credentials of that user, [google is your friend.](http://lmgtfy.com/?q=kuka+admin+password)

2. **Shutdown KRC**     
It is the green icon in the system tray.     

3. **Open a terminal and type**        
`C:\KUKA\Hardware\Manager\KUKAHardwareManager.exe -assign OptionNIC -os WIN`    
This will assign the KONI interface to Windows.

4. **Install the windows driver**    
You can find it in **C:\KUKA\Hardware\Drivers\**.        
Sometimes you will find there two folders for different Ethernet controllers, check within the Device Manager which one you need.

5. **Reboot and open the Network and Sharing Center**   
Change the settings (IP address) of the just installed Ethernet adapter to the one you want to use - within the Network adapter settings in Windows. Choose a **different** subnet than the one used by Sunrise Workbench, for example we use *160.69.69.69*.

Connect an Ethernet cable between the **KONI** interface and the Ethernet adapter on the **ROSCORE** side.

**NOTE:**    
Due to this alteration, other applications using the KONI Ethernet Port of the Cabinet won't work anymore.    
For example, any application using the native KUKA's FRI library won't be functioning, as it uses the same Ethernet Port for communication.     
To revert the change execute:   
`C:\KUKA\Hardware\Manager\KUKAHardwareManager.exe -assign OptionNIC -os RTOS`    
this will assign back the KONI interface to the Real Time OS.

[1]: https://bitbucket.org/khansari/iiwa/wiki/Home