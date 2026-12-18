# Wrench

The **Wrench** display shows a [geometry_msgs/WrenchStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/WrenchStamped.html) message as an arrow for force and an arrow with circles for torque.

![Wrench display](../doc/Wrench.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
| Force Color | Color of the force arrow. | RGB values from 0 to 255 | (204, 51, 51) |
| Torque Color | Color of the torque arrow. | RGB values from 0 to 255 | (204, 204, 51) |
| Alpha | Opacity of the arrows; 1 is opaque and 0 is transparent. | 0-1 | 1 |
| Arrow Scale | Scale of arrows. | 0.0001+ | 1 |
| Arrow Width | Width of arrows, in meters. | 0.0001+ | 1 |
