## Communication with the base station

As noted elsewhere, the code is split into several ROS packages.
Things in the `spear_rover` package are meant to be run on the rover.
Things in the `spear_station` package are meant to be run at a base station from which we control the rover.
The two communicate using [nimbro_topic_transport](https://github.com/AIS-Bonn/nimbro_network/tree/master/nimbro_topic_transport), which sends messages from a configured subset of topics between devices.
We can also SSH into the rover from the base station and run scripts on it directly (as we did in CIRC 2019), but this has some issues, such as that [rviz](https://wiki.ros.org/rviz/UserGuide) doesn't support X forwarding over SSH.

## Base station GUIs

### FlexBE

[FlexBE](https://wiki.ros.org/flexbe) provides the infrastructure for the state machine that runs during autonomous control.
Because the network connection between the rover and the base station is often poor, state machine logic must run on the rover itself.
FlexBE provides a graphical interface to define state machines for autonomous navigation and manages their synchronization and control between the rover and station.
The individual states are defined in the [spear_flexbe_states](https://github.com/UofA-SPEAR/software/tree/master/spear_behaviors/spear_flexbe_states) package.

![](images/flexbe.png)

### spearMTC

An OpenMCT plugin to display rover diagnostics such as battery or GPS position.
Currently a work in progress.

### Rover map view

This is a [React](https://reactjs.org/) app which displays the rover and predefined waypoints on a Google Map.
It was made in about three hours during CIRC 2019, is pretty rough around the edges, and will be deprecated once the diagnostics GUI is finished.