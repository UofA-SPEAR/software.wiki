## Communication with the base station

As noted elsewhere, the code is split into several ROS packages.
Things in the `spear_rover` package are meant to be run on the rover.
Things in the `spear_station` package are meant to be run at a base station from which we control the rover.
The two communicate using [nimbro_topic_transport](https://github.com/AIS-Bonn/nimbro_network/tree/master/nimbro_topic_transport), which sends messages from a configured subset of topics between devices.
We can also SSH into the rover from the base station and run scripts on it directly (as we did in CIRC 2019), but this has some issues, such as that [rviz](https://wiki.ros.org/rviz/UserGuide) doesn't support X forwarding over SSH.
