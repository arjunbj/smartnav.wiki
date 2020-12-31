This page will have an overview of each node in the repository and other tools/libraries involved

# hector_slam_local
This is a local copy of hector_slam repo to enable code modifications and changes required. This package has <JV to fill> nodes and contains everything required to run hectorslam

## 1. hector_slam
This is a meta package. It hold the `package.xml` that specifies the packages to compile when catkin is used to build the entire hector_slam library
  
## 2. hector_mapping
Function:  `HectorMappingRos.cpp/h and main.cpp`
Arguments for launch:   
Subscribers:  
Publishers:  
Remarks/Notes:  This is the main function that does the mapping within hector slam
  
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