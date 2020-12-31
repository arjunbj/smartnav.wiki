This page will have an overview of each node in the repository and other tools/libraries involved

# hector_slam_local
This is a local copy of hector_slam repo to enable code modifications and changes required. This package has <JV to fill> nodes and contains everything required to run hectorslam

## 1. hector_slam
This is a meta package. It hold the `package.xml` that specifies the packages to compile when catkin is used to build the entire hector_slam library

In order to get a sense of how hector_slam works, one can use the `tutorial.launch` within the hector_slam_launch metapackage along with a simulation or bagfile. The launch files spawns nodes `hector_mapping`, `hector_geotiff` and `hector_trajectory_server`
  
## 2. hector_mapping
Function:  `HectorMappingRos.cpp/h` and `main.cpp`

Arguments for launch: A lot of parameters important to mapping like coordinate frames , which messages to publish, important topic names are specified here. For a full list of options check `HectorMappingRos.cpp`. A sample set of parameters for simulation are set in `mapping_default.launch` within this package   
Subscribers:  `\scan` (for laser scan , topic name can be set in launch file) and `\tf` (needs at minimum a transformation between robot and laser frame)
Publishers: `\slam_out_pose`, `\slam_cloud`, `\pose_update` , `scanmatch_odom` ,`\map`
Remarks/Notes:  This is the main function that does the mapping within hector slam. Looking into this function gives an idea of the some of the important pieces of hector_slam algorithm
  
## 3. hector_geotiff
Function:  
Arguments for launch:   
Subscribers:  
Publishers:  
Remarks/Notes:  

## 4. hector_trajectory_server
Function:  
Arguments for launch:   
Subscribers:  
Publishers:  
Remarks/Notes:  

## 5. hector_imu_attitude_to_tf 

Function:  
Arguments for launch:   
Subscribers:  
Publishers:  
Remarks/Notes:  Optional Package to use imu attitude to supply a transformation. This transformation is used within hector_slam in developing the map and improving the pose

  
# gazebo_models
This package contains all the gazebo models required to run smartnav in simulation. 
## 1.< to be filled by Irfan>