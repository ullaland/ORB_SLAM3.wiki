# Welcome to the ORB_SLAM3 wiki!

## Configuration file setup

The configuration files are of type yaml and can be found in /Orbslam/ORB_SLAM3/Examples/(Stereo, Stereo-Inertial, Monocular, ...)<br />
These files contain settings deciding camera type, 1 or 2 cameras and IMU or no IMU as well as parameters of the camera.<br />

### Example extracting parameters from realsense2 D435i

Camera info can be retrieved on a camera publishing rostopics using <br /> 
<code>rostopic echo /camera/<camera_type>/camera_info</code> <br />
i.e. <code>rostopic echo/camera/infra1/camera_info</code> <br /> for the left camera with infrared emitter on the Realsense D430 series.

header: <br />
* seq: 97<br />
* stamp: <br />
   * secs: 1657613348<br />
   * nsecs: 522753477<br />
* frame_id: "camera_infra1_optical_frame"<br />

height: 480<br />
width: 848<br />
distortion_model: "plumb_bob"<br />
matrices:


<img src="https://user-images.githubusercontent.com/85866129/180426865-542937c7-2e0c-4938-8652-aef71c7de42f.png"  width="200" height="70">
<br />
<img src="https://user-images.githubusercontent.com/85866129/180435541-7919ba83-524a-4ac1-be8d-147de5905952.png"  width="450" height="70">
<br />
<br />
<br />
<p>
    <img src="https://user-images.githubusercontent.com/85866129/180428222-cc6b61c6-9321-4801-837c-2cd617c2865d.png"  width="150" height="70">
</p>
<p>
    <em>Explanation of the K matrix: <br \> fx, fy: Focal length in pixels for x and y <br \> o_x, o_y: Offset of principal point from top left corner of image frame in x and y </em>
</p>


<br />
Camera and IMU frequency can be found on a camera/vehicle using the commands: <br />
Camera: <br />
<code>rostopic hz /camera/"camera_type"/"image_type"</code> <br />
i.e <code>rostopic hz /camera/infra1/image_raw </code> <br />
IMU: <br />
<code>rostopic hz /"imu_topic"</code> <br />
i.e <code>rostopic hz /camera/imu/sample</code> <br />

## IMU to camera transformation matrix
When using IMU its important to provide a correct transformation matrix from the camera to the IMU frame
The transformation matrix is 4x4 and consists of a rotation and a translation transforming the left camera frame to the IMU frame.
This transformation can be retrieved using the Realsense SDK 2.0 "Realsense-viewer". Installation can be found on https://github.com/IntelRealSense/librealsense
<br />
To retrieve the parameters run <code>realsense-viewer</code> with a Realsense camera connected. 
![image](https://user-images.githubusercontent.com/85866129/180454169-56ba74fa-688f-408c-bc38-2c1faf242bfb.png)
Go to "More"->Calibration Data to find the matrices intirinsic parameters as well as the World to camera rotations