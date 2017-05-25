Welcome to the LaserHokuyoPointCloud wiki!

Prepare: 

# usage
step 1: set up laser scanner (Hokuyo URG-04LX-UG01) by **sudo chmod a+rw /dev/ttyACM0 **

step 2: run urg_node to get the original data from hardware by **rosrun urg_node urg_node**

step 3: run laser_aspa_pos node to publish the points by  **rosrun test2 laser_aspa_pos**