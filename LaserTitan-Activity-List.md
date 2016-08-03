## MCPTAM Improvements
* Saba: 
    * Saba to attempt to resolve delay issue based on theory, Arun to follow up.
* Arun: 
    * Make CPER default option.

## pySE3
* Abdel: 
    * Get a first version for prototyping and use, then see who else can benefit.

## LaserTitan Front End - Melissa / Jason
* Steve:     
    * Reading some papers on how to evaluate features, and define top three labs to benchmark against for feature tracking.

* Jason: Collected datasets, refined test code
    * Define persistence metrics for evaluation, run them on multiple feature/descriptor types. 
    * Look at running feature detection and tracking on all image pyramid levels
    * Look at KLT tracker
    * Fully understand the patch warping and matching classes
    * Look at Adam's adaptive thresholding on features

## LaserTitan Back End - Arun
* Arun: Parametrization in x,y,z is done, works for g2o and will work for gtsam too.   
    * Create derived class for custom Taylor factor, needs Jacobian for pose and point updates.
    * Set up a baseline optimization problem for gtsam where we can use existing classes and factors in gtsam.
    * Next up will be to require another derived class for spherical, relative factors.
    
## LaserTitan Tracker - Saba / Mohamed
* Saba: EKF now coded. Need initializations for IMU biases, done with Allan covariance method
    *  Complete unit testing of runge-kutta
    *  Prediction verification
    *  IMU specific calibration run allan variance to have an initial estimate of the noise. 
    *  Test it all out on the dataset with the covariance estimates.
    *  Complete EKF refactor, in particular the base filter.

* Mohamed: IMU only calibration, IMU-camera calibration project initiated.  
    * Convert the dataset to NED from LLA and send to Saba, based on the first dataset point as a reference point
    * Summarize Taylor camera model
    * Run kalibr tool
    * Formulate error estimation method for intrinsics to enable online intrinsic estimation

## MCPTAM Husky Demo - Stan
* Jason/Arun: The calibration experts are going to calibrate the begeezers out of the rig. 
* Jason/Stan: Test in E5 hallways. Identify most essential improvements. 
* Stan: 
    * Secure all cameras to Husky 
    * Look for a demo laptop
    * Finalize scripts for installing MCPTAM demo code in demo folder
    * Investigate the requirements for odometry integration, and get started
        * Improve prediction using odometry input
        * Filter pose estimates based on odometry threshold
    * Import the blueprint for E5 into gmapping, and fix initialization. 
    * Define initialization method for aligning blueprint map and MCPTAM solution.
    * Possibly compare AMCL solution and MCPTAM and blueprint in visualization.

## NCFRN Dataset
* Arun: Calibration for ground truth on the Waterloo test set to get calibration for GPS to camera.
    * On hold: Work on alignment of postprocessing outputs with MCPTAM solution.    
    * On hold: Use the calibration data to simultaneously plot ground truth and MCPTAM solution
* Jason: Finalizing the post processing work on the dataset
    * Get binary file containing full solution in local navigation frame decoded.
    * Fix the output from the post processed solution to be easy to import. 
    * Evaluate current dataset collection pipeline and look for efficiency gains.