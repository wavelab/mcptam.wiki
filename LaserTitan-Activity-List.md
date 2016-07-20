## MCPTAM Improvements
* Saba: CPER branch almost ready, latest tests confirm merged codes work as expected.
    * Finalize simple solution for annoying delay issue.
    * Merge current changes into CPER branch.
    * Final code review and merge into master.

## LaserTitatn Front End - Melissa / Jason
* Jason: Working with ROS/OpenCV checking out features, tried out Harris, Shi-Tomasi, more to try.
    * Evaluation of descriptors, reading some papers
    * Defining metrics for evaluation
    * Fully understand the patch warping and matching classes.
* Melissa: Suggested we need evaluation methods for the features, and the ability to switch features in MCPTAM.
    * Add in feature selection from OpenCV as a parameter in MCPTAM.

## LaserTitan Back End - Arun
* Arun: Combining different projects, Neptec using g2o as well, created base class to add edges/nodes.  
    * Create abstract class to enable switching of backends
    * Create derived classes for g2o and test.
    * Understand MCPTAM specific factors and how to implement in GTSAM
    * Create derived classes for gtsam and test.
  
## LaserTitan Tracker - Saba / Mohamed
* Saba: EKF now coded. Need initializations for IMU biases, done with Allan covariance method
    *  Saba to test it all out.

* Mohamed: IMU only calibration, IMU-camera calibration project initiated.  
    * Mohamed to define the dataset and the initializations. 
    * IMU specific calibration run allan variance to have an initial estimate of the noise. 
    * Look at Taylor camera details
    * Investigate online estimation of intrinsic calibration, talk to Arun.

## MCPTAM Husky Demo - Stan
* Arun: Ximea cameras ordered. Lenses ordered, should all be here this week. Cheaper lenses may be slower. Spare lenses identified, can be used until cheap ones arrive.
* Stan: Rig construction to commence immediately.
    * Build the rig
    * Investigate the requirements for odometry integration, and get started
        * Improve prediction using odometry input
        * Filter pose estimates based on odometry threshold
    * Come up with a reasonable estimate for when the demo can be ready. Add two weeks.
    * Import the blueprint for E5 into gmapping, and fix initialization. 
    * Define initialization method for aligning blueprint map and MCPTAM solution.
    * Possibly compare AMCL solution and MCPTAM and blueprint in visualization.

## NCFRN Dataset
* Arun: Calibration for ground truth on the Waterloo test set to get calibration for GPS to camera.
    * Confirm rotation frames are correct, not currently aligning as expected
    * Use the calibration data to simultaneously plot ground truth and MCPTAM solution
* Jason: Finalizing the post processing work on the dataset
    * Fix the output from the post processed solution to be easy to import. 
    * Evaluate current dataset collection pipeline and look for efficiency gains