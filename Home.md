Update the repo to ROS server

```catkin_prepare_release --bump {major, minor, patch}```

```bloom-release --rosdistro kinetic --track kinetic sbg_driver```

For new track : 

```bloom-release --rosdistro <ros_distro> --track <ros_distro> <your_repository_name> --edit```

(see here : [Releasing a Package for the First Time](http://wiki.ros.org/bloom/Tutorials/FirstTimeRelease#Configure_a_Release_Track))