MCPTAM is maintained for Ubuntu 14.04 and ROS Indigo only, although it REL 0.1.3 is known to work in Ubuntu 12.04 and ROS Hydro as well.  The following instructions assume you are working in Ubuntu 14.04 and ROS Indigo.

The list of required ROS packages is given below:

    $ sudo apt-get install ros-indigo-image-transport ros-indigo-image-transport-plugins ros-indigo-pcl-ros ros-indigo-libg2o

If you would like to use USB cameras that run using the `uvc_camera` node:

    $ sudo apt-get install ros-indigo-uvc-camera


### 1. Prerequisites Installation
Since MCPTAM is an extension of PTAM, we use the same image, math, and GUI libraries, namely libCVD, TooN, and GVars3. Installing libCVD, TooN and GVars3 the same process as for PTAM. The installation order matters and must follow:

1. TooN
2. libCVD 
3. GVars3


**1.1 Install TooN**

Get the latest version of TooN from the website (http://www.edwardrosten.com/cvd/toon.html). MCPTAM was developed with TooN v2.1 but also works with TooN v2.2. Installation is the usual configure, make, make install. There isn't really anything to make as it's just a bunch of headers. Follow the installation instructions on the target website.
    $ ./configure
    $ make
    $ sudo make install

**1.2 Install libCVD**

Get the latest version of libCVD from the website (http://www.edwardrosten.com/cvd/). MCPTAM was developed with release 20121025. Installation is the usual procedure of configure, make, make install. Follow the installation instructions on the target website. The following options are recommended for configure:

    $ export CXXFLAGS=-D_REENTRANT
    $ ./configure --without-ffmpeg
    $ make
    $ sudo make install

**1.3 Install GVars3**

Get the latest version of GVars3 from the website (http://www.edwardrosten.com/cvd/gvars3.html). MCPTAM was developed with version 3.0. Installation is the usual procedure of configure, make, make install. Follow the installation instructions on the target website. The following options are recommended for configure:

    $ ./configure --disable-widgets
    $ make
    $ sudo make install


### 2. Building MCPTAM

(It is assumed that you are using ROS Hydro and the Catkin build system)

Set up the ROS environment.
    
    $ source /opt/ros/indigo/setup.bash

Create a Catkin workspace for the package or use one you've defined previously.

    $ mkdir -p ~/catkin_ws/src
    $ cd ~/catkin_ws/src/
    $ catkin_init_workspace

Set up your Catkin workspace.

    $ cd ~/catkin_ws/
    $ catkin_make
    $ source devel/setup.bash

Download the MCPTAM source code from the SVN repository or the packaged compressed files, and extract into the `catkin_ws/src/` folder of the workspace.

Compile the MCPTAM source code with `catkin_make`.

    $ cd ~/catkin_ws/
    $ catkin_make

