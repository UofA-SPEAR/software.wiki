# New Member Activity

Welcome to SPEAR!

This is a little exercise that is meant to give you a gentle introduction to ROS and set up your development environment.
It will also show you how to contribute to our github repo using a pull request.

ROS (Robot Operating System) is not actually an operating system, but a bunch of libraries and programs that are useful for building robots.
You can read more about ROS [here](https://www.ros.org/about-ros/).
We use ROS for nearly all the software on the rover.

Don't be afraid to ask lots of questions, especially if you get stuck!
Also refer to the "Further Resources" section at the bottom of this page if you want to learn more about a specific skill such as using the terminal.

## 0. Prerequisites

You will need to have some sort of Linux operating system.
This can either be a native install or a virtual machine.
A native installation is preferable (performance will be much better) but a VM will do.
Any Linux distribution should work as long as you can install Docker on it.

If you want to use a virtual machine, here is a tutorial for setting one up in virtualbox on a windows host system:
https://www.lifewire.com/run-ubuntu-within-windows-virtualbox-2202098

You can google for similar tutorials for MacOS or other host operating systems.

You will need to install git on your linux system (VM or native).
On Ubuntu, this can be done as follows:

```bash
sudo apt-get install git
```

To install git on other distros see the [git website](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Once you have some sort of linux system running with git installed, you are ready to move onto the next step.
Note that from this point on, all commands should be run on the linux system (VM or native).

## 1. Use git to clone the software repo

The software repository on github is the main repo for high-level software on our rover.

You can clone this repo with the following command:

```bash
git clone https://github.com/UofA-SPEAR/software.git
```

This will create a local copy of the repo on your computer. This copy will be located in a new directory called `software`.
Once you have cloned the repo, enter the `software` directory as follows:

```bash
cd software
```

Now you should be able to run `ls` and see the contents of the software repo.

## 2. Install and set up Docker

We run all our software inside a Docker container.
Docker containers are kinda like virtual machines except they are much more lightweight.
Docker will take care of installing ROS and all the neccessary dependencies for our code.
You can learn more about Docker [here](https://www.docker.com/resources/what-container)

TODO: link to instructions for each OS and main README

## 3. Write a simple ROS publisher and subscriber

Create 2 simple ROS nodes by following our tutorial [here](https://github.com/UofA-SPEAR/software/wiki/ROS-publisher-and-subscriber).

## 4. Push to github and create a pull request

TODO

## Further Resources

### Languages

* C++ tutorial: http://www.cplusplus.com/doc/tutorial/
* Python 2 tutorial: https://docs.python.org/2/tutorial/ 
  * note: ROS uses python 2, not python 3 :(

### ROS

* Official ROS tutorials: http://wiki.ros.org/ROS/Tutorials

### Using the terminal

* Basic bash commands: https://medium.com/@jasonrigden/a-brief-tutorial-of-the-absolute-basics-of-bash-9a379c49f7a8

### Git and GitHub

* GitHub guides: https://guides.github.com/

### Tmux

* tmux cheat sheet: https://gist.github.com/MohamedAlaa/2961058
