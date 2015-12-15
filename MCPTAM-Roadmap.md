## MCPTAM Future Changelist and Prioritization 

### Top Priorities for current team 
* Integrate CPER keyframe selection as an option (for keyframe selection project)
* Develop and integrate gimballed MCPTAM (for gimballed camera integration project)
* Integrate GPS/INS measurements into tracker (for integrity monitoring project)
* Add/modularize camera models, to enable incorporation of pinhole, atan models
* Enable different point parametrizations, including cartesian
* Decompose tracker.cc to clean it up and enable easier modification

### Top priorities for new members 
* Redo feature extraction and matching frontend to use OpenCV
* Add better motion models and an EKF to the tracker 
* Add an EKF to the tracker to exploit the new GPS/INS measurements
* Integrate GTSAM and CERES as alternate backends to g2o

### Future Improvements to be assigned at some point in the future.

#### Licensing Revisions 
* Switch to OpenCV and remove dependence on Gvars3 and libCVD
* Switch to Eigen and remove dependence on TooN
* Remove all PTAM code, requires front end rewrite.
* Confirm reliance on suitesparse for g2o is not an issue 
* Ensure all licenses are BSD or better
* Remove dependency on PCL for point visualization in rviz
* Successfully port to future ros versions particularly ROS indigo on Ubuntu 14.04

#### Front End Performance
* Ability to switch between feature types (SIFT, SURF, GPU-SURF, CENSURE, DAISY, ORB, all OpenCV options)
* Template the camera model so we can swap between Taylor, atan and pinhole.
* Point parametrizations
* Tracker should be upgraded to EKF with interchangeable motion models.
* Use sparse visual odometry too, not just features in the map
* Update map data during tracking, and maintain additional feature parameters to be used in backend
* Integrate continuous time SLAM 
* Integrate multi-rate EKFs with delays
* Integrate direct and dense visual odometry methods
* Robustify pruning and management of features
* Integrate IMU and GPS into the tracker
* Improve use of features with poor depth, features at infinity
* Identify failures in translation tracking
* Tracker integrity monitoring relative to other sensors
* Add outlier rejection - parity/ransac on features
* Active identification of loop closures

#### Back end Performance 
* Integrate IMU/GPS measurements into bundle adjustments
* Enable switch between g2o, GTSAM and CERES, using box+ manifolds.
* Keyframe selection methods
* Look at pose graph only optimizations
* Dynamic covariance scaling and other robust costs
* Local vs global bundle adjustments
* Look at local maps and submapping instead of one big map.
* Look at dense backend methods (DTAM, Sibley etc.)

#### Calibration 
* Improved robustness of calibration from cameras to IMU
* Enhanced ability for field calibration (even better instructions for existing tools)
* Automate system identification parameter optimization from flight data
* Sensitivity to errors in calibration parameters for all sensors
* Calibration of gimbal axes of rotation and encoder values.
* Automated calibration of GPS location, IMU location, altimeter, camera centers and CG of vehicle
* Online calibration parameter updating

#### Initialization
* Improve scale recovery during takeoff with non-overlap
* Improve feature tracking and map updates in first seconds of flight
* Consider heavy reliance on takeoff motion prior, IMU/GPS data should help significantly
* Define best camera configurations for initialization

#### Processing platform customization 
* Parallelization of feature extraction
* Parallelization of other parts of the code
* Profiling on different hardware
* TK1 experiments and other embedded platform experiments

#### Code refinements
* Make code much more modular
* Make code much better documented
* Match coding practice for ROS release
* Maintain wiki and instructional videos
* Ensure many more parameters can be set in the launch file, and document all launch file parameters
