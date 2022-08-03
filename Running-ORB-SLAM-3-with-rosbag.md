# Running ORB-SLAM 3 with rosbag
(In case dockerfile is not able to build and source use these commands in the terminal you run the ORB-SLAM 3 node: 
First time using docker container

``echo 'ROS_PACKAGE_PATH=/opt/ros/noetic/share:/ORB_SLAM3/Examples/ROS'>>~/.bashrc && source ~/.bashrc`` (check ROS distro!)
``cd ~/ORB-SLAM3``
``chmod +x build_ros.sh``
``chmod +x build.sh``


To launch ORB-SLAM 3 with Pangloin viewer make sure that you have built and sourced ROS.


``rosrun ORB_SLAM3 Stereo Vocabulary/ORBvoc.txt Examples/Stereo-Inertial/Realsense_monocrome.yaml true``


ORB-SLAM 3 takes input from 1-3 rostopics depending on your desired configuration of number of cameras and if IMU should be used.
The 4 topics used as input are /imu , /camera/image_raw , /camera/left/image_raw , /camera/right/image_raw. If your recorded rosbagfile uses different topics for the sensors simply map the topics to ORB-SLAM 3 topics when running "rosbag play"
Example for stereo-inertial run: 


``rosbag play <bagfilename> --pause <left_camera_topic>:=/camera/left/image_raw  <right_camera_topic>:=/camera/right/image_raw <imu_topic>:=/imu``