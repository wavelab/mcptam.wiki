## MCPTAM Improvements
* Saba: CPER branch almost ready, latest tests confirm merged codes work as expected.
    * Make an issue to resolve annoying delay problem.
* Arun: 
    * Final quick code review and merge into master.

## LaserTitan Front End - Melissa / Jason
* Jason: Working with ROS/OpenCV checking out features, tried out Harris, Shi-Tomasi, more to try.
    * Reading some papers on how to evaluate features
    * Defining metrics for evaluation
    * Converting to parameters
    * Clean up readme to not be uvc_cam specific
    * Fully understand the patch warping and matching classes.
* Melissa: Suggested we need evaluation methods for the features, and the ability to switch features in MCPTAM.
    * Add in feature selection from OpenCV as a parameter in MCPTAM.
* Steve: 
    * Test it out. 

## LaserTitan Back End - Arun
* Arun: Combining different projects, Neptec using g2o as well, created base class to add edges/nodes.  
    * Set up a baseline optimization problem for gtsam where we can use existing classes and factors in gtsam.
    * Create derived classes for gtsam and test.
  
## LaserTitan Tracker - Saba / Mohamed
* Saba: EKF now coded. Need initializations for IMU biases, done with Allan covariance method
    *  Complete unit testing of runge-kutta
    *  Prediction verification
    *  IMU specific calibration run allan variance to have an initial estimate of the noise. 
    *  Test it all out on the dataset with the covariance estimates.
    *  Complete EKF refactor, in particular the base filter.

* Mohamed: IMU only calibration, IMU-camera calibration project initiated.  
    * Summarize Taylor camera model
    * Run kalibr tool
    * Formulate error estimation method for intrinsics to enable online intrinsic estimation

## MCPTAM Husky Demo - Stan
* Jason/Arun: The calibration experts are going to calibrate the begeezers out of the rig. 
* Jason/Stan: Test in E5 hallways. Identify most essential improvements. 
* Stan: Rig construction to commence immediately.
    * Set up scripts for installing MCPTAM demo code
    * Investigate the requirements for odometry integration, and get started
        * Improve prediction using odometry input
        * Filter pose estimates based on odometry threshold
    * Import the blueprint for E5 into gmapping, and fix initialization. 
    * Define initialization method for aligning blueprint map and MCPTAM solution.
    * Possibly compare AMCL solution and MCPTAM and blueprint in visualization.

## NCFRN Dataset
* Arun: Calibration for ground truth on the Waterloo test set to get calibration for GPS to camera.
    * Work on alignment of postprocessing outputs with MCPTAM solution.    
    * Use the calibration data to simultaneously plot ground truth and MCPTAM solution
* Jason: Finalizing the post processing work on the dataset
    * Fix the output from the post processed solution to be easy to import. 
    * Evaluate current dataset collection pipeline and look for efficiency gains.