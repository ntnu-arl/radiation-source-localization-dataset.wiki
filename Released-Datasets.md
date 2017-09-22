This page provides datasets collected on-board a Micro Aerial Vehicle(MAV) during the experiments performed and published in: 
_"Visual Saliency–aware Receding Horizon Autonomous Exploration with Application to Aerial Robotics"_

***Datasets***
1. Flying arena:
* [Download the dataset following this link](https://www.cse.unr.edu/~kalexis/datasets/icra2018-vsep-datasets/VSEP_Arena.bag)
2. Machine shop: 
* [Download the dataset following this link](https://www.cse.unr.edu/~kalexis/datasets/icra2018-vsep-datasets/VSEP_MachineShop.bag)

These datasets contain stereo images, synchronized IMU measurements, odometry, occupancy map and corresponding visualizations for each of the planning steps. The provided datasets were collected during the experiments of our system using an on-board computer running Ubuntu 14.04 and ROS Jade. A list of rosbag published topics and their brief description is  provided below: 

* `/cam0/image_raw, /cam1/image_raw`: left and right camera images

* `/cam0/image_rect`: a rectified image from left camera used for saliency detection

* `/imu0`: IMU data from UM7 sensor

* `/rovio/odometry_body`: odometry and pose estimates by visual inertial sensors

* `/bestPlanningPath`: visualization markers show the best path generated from the first layer of the exploration planner

* `/bestReplanningPath`: visualization markers show the best path generated from the saliency based second layer of the planner

* `/nbvplanner/octomap_occupied`: occupied voxels of the octomap colorized by saliency property (red: salient voxel, green: salient but inhibited voxel, blue: normal voxel)