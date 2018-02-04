# ICS communication

## Looking at 2017-semi repo
`2017-semi/kondo_driver/src/khr_driver.cpp` is the demo program that does nothing to the servos, but communicates with them. Il faut l'examiner prêcisément.

### ros topics
Publishes to:
* servo_state(sensor_msgs::JointState)
* joint_state(sensor_msgs::JointState)
* sensor_state(sensor_msgs::JointState)

Subscribes to:
* command/joint_state(sensor_msgs::JointState):
First sanitises the message with sanitiseJointState(), converts the angles specified in the msg into servo values with angle2servo()(which is defined in ??), then calls upon all_servo_action() to move servos
* command/gain(sensor_msgs::JointState):
goes through a similar process as command/joint_state, to change the gains(what Kondo calls the "stretch"?) for servos.
Uses services:
* get_

### functions
#### sanitiseJointState()
re-arranges the contents of Joint states based on their names. The order is defined inside this function, but it also uses a variable "KHR_DOF" defined elsewhere.

#### main()
1. set ROS stuff
1. 
