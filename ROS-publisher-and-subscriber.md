# How to write a simple ROS publisher and subscriber

TODO: write instructions for editing on host and compiling in contaiin container.

We are going to create 2 ROS nodes.
A "node" in ROS is a small program that is used to accomplish a specific task.
One node will be a publish messages, and the other will listen to those messages.

As a side note, there is a full ROS tutorial [here](http://wiki.ros.org/ROS/Tutorials).
You can go through that if you wish, or you can simply follow the instructions below.
This tutorial has been adapted from the ["Writing a Simple Publisher and Subscriber (Python)"](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29) page.

We will be writing these nodes in python for simplicity's sake.
You can find a tutorial for C++ on the ROS website.

## Publisher

In the directory `software/spear_rover/nodes`, create a new file called `talker.py`.
You can create and edit this file outside the docker container (in your virtual machine if you are using one or in your host machine if you have a native linux install).
In this file, paste the following code:

```python
#!/usr/bin/env python
import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('my_topic`, String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    while not rospy.is_shutdown():
        msg = "Current time: %s " % rospy.get_time()
        msg += "insert your own message here!"
        rospy.loginfo(msg)
        pub.publish(msg)
        rate.sleep()

if __name__ == "__main__":
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```

Once you have created the file `talker.py`, run this command in the `software/spear_rover/nodes` directory to make sure it is executable:

```bash
chmod +x talker.py
```

## Explanation of publisher code

I'll go line by line and explain the code above.

```python
#!/usr/bin/env python
```

This tells the computer to execute the file using the python interpreter (as opposed to the interpreter for some other language like bash).

```python
import rospy
from std_msgs.msg import String
```

The first `import` line imports the base ROS python library.
Every ROS node in python must do this.
The next line imports the `String` message type.
ROS has a bunch of message types but right now we will just be publishing `String` type messages.

```python
def talker():
```

Here we are defining a python function that will publish messages for us.

```python
    pub = rospy.Publisher('my_topic`, String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
```

This tells ROS to create a new publisher that will publish to a topic called `my_topic`.
Every ROS message must be assigned a topic to be published under.
This line also tells ROS that the node will publish `String` type.
The `queue_size=10` argument tells ROS to queue up to 10 messages if a subcribing node is not reading them fast enough.
The line `rospy.init_node('talker', anonymous=True)` registers this ROS node with the ROS Master under the name `talker` so that it can communicate with other ROS nodes.
The argument `anonymous=True` ensures this node has a unique name.

```python
    rate = rospy.Rate(10) # 10hz
```

This line defines the rate at which the node will publish messages.
The variable `rate` will be used later in the loop.

```python
    while not rospy.is_shutdown():
```

This line begins a while loop so that our node can repeatedly publish messages.
The bit `rospy.is_shutdown()` is to make sure the loop exits when the user presses Ctrl-C or otherwise stops the node.

```python
        msg = "Current time: %s " % rospy.get_time()
        msg += "insert your own message here!"
        rospy.loginfo(msg)
        pub.publish(msg)
```

These lines create a new message and publish it.
You can go ahead and change the string `"insert you own message here!"` to say whatever you want!

Note that the line `rospy.loginfo(msg)` is not neccessary.
It just prints out the message you created to the terminal.

```python
        rate.sleep()
```

Finally, this line causes the loop to wait momentarily so that the node does not publish faster than the rate we specified earlier.
