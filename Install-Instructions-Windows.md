# Install Instructions Windows

This will walk you through installing Docker on windows.

## Install Docker Toolbox

For our software, you will need to use the older "Docker Toolbox" package instead of the new "Docker Desktop" package. This is because we will run Docker inside a linux VirtualBox VM in order to run GUI applications by forwarding to the VM's x server.

Follow the instructions here to install Docker Toolbox.

Note that you don't have to reinstall VirtualBox if you already have it.

https://docs.docker.com/toolbox/toolbox_install_windows/

## Create a linux VM in VirtualBox

If you already have a linux VM in VirtualBox, then you can skip this step.

Otherwise, here is a tutorial to create a Ubuntu VM in VirtualBox on Windows:
https://itsfoss.com/install-linux-in-virtualbox/

Note that it doesn't really matter which distro or version you install.

Make sure you give your VM adequate disk space and ram.

## Install Git in the VM

You will need to install git in order to clone and work on our repo.

On Ubuntu, git can be installed as follows:

```bash
sudo apt-get install git
```

To install git on other distros see the [git website](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

## Clone our repo in the VM

In your linux VM, run:

```bash
git clone https://github.com/UofA-SPEAR/software.git
```

This will create a new directory called `software`.
Enter this new directory by running `cd software`.

## Set up Docker in the VM

From this point, you should be able to follow the instructions in the main README of the sofware repo:

https://github.com/UofA-SPEAR/software

Start at "Docker setup and install instructions".
Run the listed commands in your linux VM.
Note that whenever the README refers to a "host" machine or system, this refers to your linux VM, not your Windows system.

Note that after you add your user to the "docker" group, you may have to restart the VM, not just log out.
