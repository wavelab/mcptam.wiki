#MCPTAM Active Issues

## Improvements
* Saba: CPER branch almost ready, latest tests confirm merged codes work as expected.
    * Finalize simple solution for annoying delay issue.
    * Merge current changes into CPER branch.
    * Final code review and merge into master.

##Front End - Melissa / Jason
* Jason: Working with ROS/OpenCV checking out features, tried out Harris, Shi-Tomasi, more to try.
    * Evaluation of descriptors, reading some papers
    * Defining metrics for evaluation
    * Fully understand the patch warping and matching classes.
* Melissa: Suggested we need evaluation methods for the features, and the ability to switch features in MCPTAM.
    * Add in feature selection from OpenCV as a parameter in MCPTAM.
    * Fully understand the patch warping and matching classes.

##Back End - Arun
* Arun: Combining different projects, Neptec using g2o as well, created base class to add edges/nodes.  Can now create derived classes for g2o and gtsam. Works for g2o, gtsam in progress
    * Complete gtsam derived class for Neptec code
    * Investigate base class definition requirements for mcptam
    * Understand MCPTAM specific factors and how to implement in GTSAM

##Tracker - Saba / Mohamed
* Saba: Making solid progress on the EKF. Main framework in place, implement specific functions 
     * Finalize linearization of f, g, h functions
     * Clean up handling of noise.

* Mohamed: IMU only calibration, IMU-camera calibration project initiated.  Kelly and Furgale work reviewed 
    * IMU specific calibration run allan variance to have an initial estimate of the noise. 
    * Look at Taylor camera details
    * Investigate online estimation of intrinsic calibration, talk to Arun.

##Husky Demo - Stan
* Arun: Ximea cameras ordered. Lenses ordered, should all be here in a week-ish.
* Stan: Waiting for cameras to arrive prior to starting. 
    * Build the rig
    * Investigate the requirements for odometry integration, and get started
        * Improve prediction using odometry input
        * Filter pose estimates based on odometry threshold
    * Come up with a reasonable estimate for when the demo can be ready. Add two weeks.

## NCFRN Dataset
* Arun: Calibration for ground truth on the Waterloo test set to get calibration for GPS to camera.
    * Confirm rotation frames are correct, not currently aligning as expected
    * Use the calibration data to simultaneously plot ground truth and MCPTAM solution
* Jason: Finalizing the post processing work on the dataset
    * Fix the output from the post processed solution to be easy to import. 
    * Evaluate current dataset collection pipeline and look for efficiency gains