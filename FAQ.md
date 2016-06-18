### FAQs and Troubleshooting

#### **Which version of Sunrise.OS/Sunrise Workbench is supported?**   
In general, the stack relies on the **Connectivity** package of **Sunrise Workbench**. Therefore you need a version of **Sunrise Workbench** with that package installed.    
If you plan to buy an iiwa and you want to use **iiwa_stack**, be clear with **KUKA** that you need Connectivity.    
The **Connectivity** package is not available for every version of **Sunrise.OS**, so far it was available for odd versions (*1.5, 1.7, 1.9*).     
If you don't have the **Connectivity** package, ask **KUKA** for it.        
If you have a version of **Sunrise.OS** that doesn't support **Connectivity**, ask **KUKA** for a newer version that supports it.      
Do you have the newest version of Sunrise.OS and it doesn't support **Connectivity**? [Read about downgrade...](https://github.com/SalvoVirga/iiwa_stack/wiki/FAQ#i-have-sunrise-version-xxx-can-i-downgrade-to-a-previous-version)

#### **I have Sunrise version x.x.x, can I downgrade to a previous version?**   
You **can't by yourself** downgrade to a previous version of Sunrise.     
With every new version you install also a new PDS Firmware on the robot, that can only be reverted by KUKA itself and I am not sure they normally do it for customers. Ask them.

#### **Is Gravity Compensation mode supported?**       
It is within [ROSMonitor](https://github.com/SalvoVirga/iiwa_stack/wiki/rosmonitor) and your could achieve the same behaviour [changing the control mode at runtime](https://github.com/SalvoVirga/iiwa_stack/wiki/controlmode).
Check also issue [#6](../issues/6)