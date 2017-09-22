This page provides datasets collected on-board a Micro Aerial Vehicle(MAV) during the experiments performed and published in: 
_"Radiation Source Localization in GPS–denied Environments using Aerial Robots"_.

***Datasets***
1. Autonomous Source Search:
* In this experiment the robot explores an unknown environment. It continues exploring the environment until it has found three dwell points with readings above background radiation. The robot then engages the source seeking path planner which guides the robot to obtain measurements at locations which will improve the source position estimate.
* [Download the dataset by following this link](https://www.cse.unr.edu/~kalexis/datasets/icra2018-nuclearized-robotics/autonomous_source_search.bag)
2. Source Localization with Concrete Blocks:
* In this experiment the robot follows a predetermined trajectory, flying in a grid pattern around the source. The radiation source is shielded on two sides by a cinder block wall which attenuates readings by about 50%.  
* [Download the dataset by following this link](https://www.cse.unr.edu/~kalexis/datasets/icra2018-nuclearized-robotics/souce_localization_with_concrete_blocks.bag)

These datasets contain stereo images, synchronized IMU measurements, odometry, occupancy map and corresponding visualizations for the source localization algorithm. The provided datasets were collected during the experiments of our system using an on-board computer running Ubuntu 14.04 and ROS Jade. A list of rosbag published topics and their brief descriptions are  provided below: 

* `/bestNucPlanningPath`: Best path determined by the planner after the source localization phase has begun.
* `/bestPlanningPath`: Best path determined by the planner before the source localization phase has begun.
* `/cam0/image_raw`, `/cam1/image_raw`: Raw image from the left and right cameras.
* `/imu0`: IMU data used for visual inertial localization.
* `/nuc_planner/octomap_free`: Volumetric representation of the environment - free space.
* `/nuc_planner/octomap_occupied`: Volumetric representation of the environment - occupied space.
* `/rad/apol_spheres`: Marker message showing the iso-parametric spheres generated at each dwell point.
* `/rad/count_array_ch_1`: Radiation count data reported at 10Hz.
* `/rad/dwell_points`: Marker message indicating where the robot dwells to collect measurements for source localization.
* `/rad/intersections`: Marker message showing the circles of intersections between the /apol_spheres.
* `/rad/p_val_markers`: Marker message indicating points on the circles of intersection which are evaluated as potential source locations. 
* `/rad/source_est`: Marker message indicating the current iteration's source position estimate.
* `/rad/source_est_candidates`: Marker message showing the highest probability intersection points from which the source estimate is derived.
* `/rovio/odometry`: Marker message showing the odometry positions from Rovio.
* `/rad/nearest_voxel_est`: Marker message showing the nearest voxel to the source position estimate.