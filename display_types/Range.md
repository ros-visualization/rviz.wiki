# Range

![Range display](../doc/RangeDisplay.png)

The **Range** display shows [sensor_msgs/Range](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Range.html) measurements as cones. Each cone starts at the origin of the frame in the message header and fans out in that frame's +X direction.

To display multiple ranges (for example, from a robot with several sonars), publish a TF frame at each sonar location and publish each range message with the corresponding `frame_id` in its header. Set **Buffer Length** in the Range display properties to the number of range sensors.

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | Topic on which to listen for Range messages. | | |
| Color | Color of the range cones. | | |
| Alpha | Opacity of the range cones; 0 is transparent and 1 is opaque. | 0-1 | 0.5 |
| Buffer Length | Number of measurements to show; only the most recent cones are displayed. | 1+ | 1 |

This display was introduced in Electric.
