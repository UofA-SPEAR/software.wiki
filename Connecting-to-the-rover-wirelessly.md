We connect to the rover using two routers, one on the rover itself and one at the base station. So our connection looks like laptop <-> station router <-> rover router <-> rover.

## Router and base station configuration

The routers are configured as follows:
1. **Base station router**
  - device name: SPEAR Station
  - network mode: bridge
  - wireless mode: access point
  - ssid: SPEAR
  - ip address: 192.168.1.20
  - username/password: see the appropriate file on google drive
2. **Rover router**
  - device name: SPEAR Rover
  - network mode: bridge
  - wireless mode: station
  - ssid: SPEAR
  - ip address: 192.168.1.21
  - username/password: see the appropriate file on google drive
3. **Laptop**: the laptop is connected to the base station router via ethernet. In Ubuntu 18.04, make a new wired network configuration (under "Network" in settings) with IPv4 method `Manual`, ip address `192.168.1.<something>`, and netmask `255.255.255.0`. Change `<something>` to some number to customize your IP address to whatever you want. The code is a total mess right now so you may have to manually change `ROS_IP` in `docker-compose.yml` to this address (note -- as far as I know just using 127.0.0.1 in `docker-compose.yml` does not work).
4. **Rover**: the rover connection functions almost identically to the base station connection. The tx2 right now contains a premade configuration (called `SPEAR Station` or something similar) with ip address `192.168.1.61`.

> Note -- Currently connecting to the rover is only tested using the Docker configuration (with the network setup done natively in Linux). You may be able to get this working in a VM but it would require configuring the wired network connection in Windows and somehow giving the VM access to it.

We plan to eventually route all communication between the rover and the base station to nimbro_topic_transport, which directly sends ros topics over a network (ros can also do this automatically but nimbro_topic_transport gives more control over the process). Currently however we just run ros nodes on both the base station (in docker) and the rover (over ssh) and use ROS_MASTER_URI to tell ros where to send the topics. To set this up,

- **At the base station**, `ROS_MASTER_URI` should be `http://192.168.1.61:11311` and `ROS_IP` should be the IP address of the laptop.
- **At the rover**, `ROS_MASTER_URI` should be `http://192.168.1.61:11311` and `ROS_IP` should be `192.168.1.61` (of course, these would change if the tx2 IP address changed).

Ideally, these environment variables should be set up by `docker-compose.yml` or `unpack.sh`. In practice, until we improve the code you should probably double-check before running things.