# Effort

The **Effort** display shows a [sensor_msgs/JointState](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/JointState.html) effort message as circled arrows around each revolute joint in the robot.

![Effort display](../doc/Effort.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | The topic to subscribe to. | Any valid graph resource name | Empty string |
| Alpha | How opaque to draw the arrows. | 0-1 | 1 |
| Width | The width of the arrow, in meters. | 0.0001+ | 1 |
| Robot Description | The parameter to retrieve the URDF from. Uses `searchParam()` to search up the parameter tree for the specified value. | Any valid graph resource name | `robot_description` |
