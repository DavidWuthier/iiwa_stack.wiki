This package allows to communicate with the a KUKA IIWA LRW side using ROS messages inside iiwa_msgs.
It is strongly suggested to have a look at the toy example [here](https://github.com/SalvoVirga/iiwa_stack/blob/master/iiwa_ros/src/main.cpp).

As you can see there, you just need to create your iiwaRos object and use its get and set methods to receive individual messages or prepare them to be sent with the publish method.

iiwa_ros only uses iiwa_msgs, but of course you can also use standard ROS messages if you want (from std_msgs, geometry_msgs and so on).