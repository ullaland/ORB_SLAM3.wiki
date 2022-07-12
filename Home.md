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
D: [0.0, 0.0, 0.0, 0.0, 0.0]
K: [421.09368896484375, 0.0, 421.5296630859375, 0.0, 421.09368896484375, 234.677734375, 0.0, 0.0, 1.0]
K: $$ \begin{matrix}[pixel focal length x (fx) & 0 & offset of principal point from top left corner of image frame in x (o_x) \\
       0 & fy & o_y \\
       0 & 0 & 1] \end{matrix}$$
 
R: [1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]
P: [421.09368896484375, 0.0, 421.5296630859375, 0.0, 0.0, 421.09368896484375, 234.677734375, 0.0, 0.0, 0.0, 1.0, 0.0]
binning_x: 0
binning_y: 0
roi: 
  x_offset: 0
  y_offset: 0
  height: 0
  width: 0
  do_rectify: False

$\sqrt{3x-1}+(1+x)^2$

Colons can be used to align columns.

| K  |  |  |
| ------------- |-------------| -----|
| fx | 0  | $$o_x$$ |
| 0  | fy | $$o_y$$ |
| 0  | 0  |   1 |

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3