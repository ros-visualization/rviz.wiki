# Odometry

The **Odometry** display accumulates [nav_msgs/Odometry](https://docs.ros.org/en/rolling/p/nav_msgs/msg/Odometry.html) messages over time, showing them as arrows.

![Odometry display](../doc/Odometry.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Color | Color of the arrows. | RGB values from 0 to 255 | (255, 25, 0) |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
| Position Tolerance | Linear distance, in meters, the odometry must change before a new arrow is spawned. | 0.0001+ | 0.1 |
| Angle Tolerance | Angular distance the odometry must change before a new arrow is spawned. | 0.0001-1 | 0.1 |
| Keep | Number of arrows to keep before old ones disappear. Zero retains an unlimited number (which can be dangerous). | 0+ | 100 |
