# Linear Inverted Pendulum Mode
Implemented on just one axis for now

*lipm.py* calculates the joint angles for a cycle, and saves it to a .yaml file. *loadYAML.py* reads from it and publishes to the /kondo_driver/command/joint_state ROS topic.

## lipm.py
Uses the ikpy library, along with several other libraries upon which ikpy is dependent. So use the Anaconda environment.
