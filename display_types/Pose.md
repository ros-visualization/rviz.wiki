# Pose

The **Pose** display shows a [geometry_msgs/PoseStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PoseStamped.html) message as either an arrow or a set of axes.

![Pose display](../doc/Pose.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
| Shape | Shape used to show the pose. | Arrow, Axes | Arrow |

## Arrow properties

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Color | Color of the arrow. | RGB values from 0 to 255 | (255, 25, 0) |
| Alpha | Transparency of the arrow. | 0-1 | 1 |
| Shaft Length | Length of the arrow shaft, in meters. | 0.0001+ | 1 |
| Shaft Radius | Radius of the arrow shaft, in meters. | 0.0001+ | 0.1 |
| Head Length | Length of the arrow head, in meters. | 0.0001+ | 1 |
| Head Radius | Radius of the arrow head, in meters. | 0.0001+ | 0.1 |

## Axes properties

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Axes Length | Length of each axis, in meters. | 0.0001+ | 1 |
| Axes Radius | Radius of each axis, in meters. | 0.0001+ | 1 |
