## MCPTAM Husky Demo - Stan
* Jason/Stan: Test in E5 hallways. Identify most essential improvements. 
* Stan: 
    * Stan to buy T60.
    * Get odom into tracker thread
    * Convert odom into SE(3) motion.
        * Filter pose estimates based on odometry threshold
    * Import the blueprint for E5 into gmapping, and fix initialization. 
    * Define initialization method for aligning blueprint map and MCPTAM solution.
    * Solve gear issue
    * Replace timing belts


## MCPTAM Improvements
* Saba: 
    * Add flags to tell tracker when new keyframe points are in map.
    * Automatically adjust entropy threshold before keframe points are included in map.    
* Arun: 
    * Make CPER default option.
*Jason: 
    * Add improvements to calibration to Roadmap for LaserTitan, add more checkerboard detections, complete loop closure, faster graph optimization. 

## pySE3
* Abdel: 
    * Make it a repo and add instructions, issue remaining (gradients)

## LaserTitan Front End - Melissa / Jason
* Steve:     
    * Reading some papers on how to evaluate features, and define top three labs to benchmark against for feature tracking.

* Jason: Collected datasets, refined test code
    * Finalize rqt reconfigure and all the options/parameter bounds
    * Add klt tracking as one of the options 
    * Investigate openCV evaluation code, with different datasets
    * Try grid and pyramid levels in openCV
    * Fully understand the patch warping and matching classes
    * Add fast thresholding method as a parameter static, adaptive
    * Define persistence metrics for evaluation, run them on multiple feature/descriptor types. 
    * Fiddle with Adam's adaptive thresholding to see what can be modified to improve tracking in mcptam

## LaserTitan Back End - Arun
* Arun: Taylor factor Jacobians for pose and point updates.   
    * Finalize implementation of derived class, try out with xyz parametrization
    * Next up will be to require another derived class for spherical, relative factors.
    
## LaserTitan Tracker - Saba / Mohamed
* Saba: EKF now coded. Need initializations for IMU biases, done with Allan covariance method
    *  Prediction verification unit test
    *  IMU specific calibration run allan variance to have an initial estimate of the noise. 
    *  Test it all out on the dataset with the covariance estimates.
    *  Convert the dataset to NED from LLA, based on the first dataset point as a reference point
    *  Complete EKF refactor, in particular the base filter.

* Mohamed: IMU only calibration, IMU-camera calibration project initiated.  
    * Summarize Taylor camera model
    * Run kalibr tool
    * Formulate error estimation method for intrinsics to enable online intrinsic estimation

## NCFRN Dataset
* Arun: Calibration for ground truth on the Waterloo test set to get calibration for GPS to camera.
    * Get wander angle from tool and do the conversion ourselves.
    * On hold: Work on alignment of postprocessing outputs with MCPTAM solution.    
    * On hold: Use the calibration data to simultaneously plot ground truth and MCPTAM solution
* Jason: Finalizing the post processing work on the dataset
    * Decode binary file containing full solution in local navigation frame decoded.
    * Fix the output from the post processed solution to be easy to import. 
    * Evaluate current dataset collection pipeline and look for efficiency gains.