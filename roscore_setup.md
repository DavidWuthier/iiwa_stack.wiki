### Roscore side

1. **Install ROS KINETIC** (also working on Indigo) (if not already there) as described at http://wiki.ros.org/kinetic/Installation/Ubuntu. (till section 1.7)   
   It's also a good idea to install the python catkin tools     
   `sudo apt-get install python-catkin-tools`

2. **Clone this repository to your workspace** (you can omit the first 3 commands if you already have one) :   
`mkdir ros_ws && cd ros_ws && mkdir src`          
`catkin_init_workspace`   
`git clone https://github.com/SalvoVirga/iiwa_stack.git src/iiwa_stack` 


3. **Download dependences** :      
`rosdep install --from-paths src --ignore-src -r -y`

4. **Build the workspace** :  
`catkin build`

5. **Source workspace** :    
`source devel/setup.bash`

6. **Setup network** :    
Open   
`gedit ~/.bashrc &`    
and append these two lines at the end     
`export ROS_IP=xxx.xxx.xxx.xxx`      
`export ROS_MASTER_URI=http://$ROS_IP:11311`   
With *xxx.xxx.xxx.xxx* an IP address on the same subnet of the one you used in the [**SUNRISE**](cabinet_setup) setup. Also, configure the network interface - within your Operating System - you are going to use with the same IP address. For example, we use *160.69.69.100*.    

7. **Open a terminal and ping the KONI port of the cabinet**.     
In **our case** : `ping 160.69.69.69`     
if you get an answer, everything is ready.  