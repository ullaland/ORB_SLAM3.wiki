Welcome to the ORB_SLAM3 wiki!

Using camera parameters in configuration files.
Example extracting parameters from realsense2 D435i

camera info found using rostopic echo /camera/infra1/camera_info

header: 
  seq: 97
  stamp: 
    secs: 1657613348
    nsecs: 522753477
  frame_id: "camera_infra1_optical_frame"
height: 480
width: 848
distortion_model: "plumb_bob"

![equation(1)](https://user-images.githubusercontent.com/85866129/179522676-939529ca-5846-457e-9cb4-08aaae0b92c3.png)

![equation](https://user-images.githubusercontent.com/85866129/179522608-84295211-d9c4-4973-a9bb-8297c3fbf1bb.png)


![equation(4)](https://user-images.githubusercontent.com/85866129/179525616-3aba0049-9c9d-46ed-b88f-9c559a926c09.png)

binning_x: 0
binning_y: 0
roi: 
  x_offset: 0
  y_offset: 0
  height: 0
  width: 0
  do_rectify: False

Explanation: K matrix consist of these variables

![equation(2)](https://user-images.githubusercontent.com/85866129/179522749-12b49877-8c1a-45cc-bea7-8761de22be25.png)

fx, fy: Focal length in pixels for x and y 

o_x, o_y: Offset of principal point from top left corner of image frame in x and y