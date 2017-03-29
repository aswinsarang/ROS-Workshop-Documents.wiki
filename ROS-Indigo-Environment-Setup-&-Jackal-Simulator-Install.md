# 1. Environment setup
Edit the local bash environment to add a few useful aliases:

`gedit ~/.bashrc`

Add the following lines to the end of the file each provides a few shortcuts:

`source /opt/ros/indigo/setup.bash`

`alias sws='source ./devel/setup.bash'`

`alias ss='cd ~/workshop_ws'`
# 2. Getting rosinstall
rosinstall (/rosinstall) is a frequently used command-line tool in ROS that is distributed separately. It
enables you to easily download many source trees for ROS packages with one command.
To install this tool on Ubuntu, run:

`sudo apt-get install python-rosinstall`

`sudo apt-get update`

# 3. Install git

`sudo apt-get install git`

# 4. Install Jackal Simulator

`sudo apt-get install ros-indigo-jackal-simulator ros-indigo-jackal-desktop`

Close your terminal and open a new one to make the changes effective

# 5. Create workspace in your home directory

`mkdir -p ~/workshop_ws/src`

`cd ~/workshop_ws/src`

`catkin_init_workspace`

`cd ..`

`catkin_make`

`cd src`

`git clone https://github.com/aswinsarang/jackal.git`

`git clone https://github.com/aswinsarang/ROS-Workshop-Documents.git`

`cd ..`

`catkin_make`