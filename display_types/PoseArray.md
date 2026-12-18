# Pose Array

The **Pose Array** display shows a [geometry_msgs/PoseArray](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PoseArray.html) message as a collection of 2D or 3D arrows, or coordinate axes.

![Pose array with 2D arrows](../doc/PoseArray.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Shape | Shape of the poses. | Arrow (Flat), Arrow (3D), Axes | Arrow (Flat) |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |

## Arrow (Flat)

The arrows point in the X direction of each pose, with the arrow face orthogonal to the Z axis.

| Property     | Description                 | Valid values             | Default      |
|--------------|-----------------------------|--------------------------|--------------|
| Color        | Color of the arrows.        | RGB values from 0 to 255 | (255, 25, 0) |
| Alpha        | Transparency of the arrows. | 0-1                      | 1            |
| Arrow Length | Length of the arrows.       |                          | 0.3          |

## Arrow (3D)

This representation is similar to arrows from a [visualization_msgs/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html). Arrows point in the X direction of each pose.

![Pose array with 3D arrows](../doc/pose_array_arrows.png)

| Property     | Description                    | Valid values             | Default      |
|--------------|--------------------------------|--------------------------|--------------|
| Color        | Color of the arrows.           | RGB values from 0 to 255 | (255, 25, 0) |
| Alpha        | Transparency of the arrows.    | 0-1                      | 1            |
| Head Radius  | Radius of the arrow head base. |                          | 0.03         |
| Head Length  | Length of the arrow head.      |                          | 0.07         |
| Shaft Radius | Radius of the arrow shaft.     |                          | 0.01         |
| Shaft Length | Length of the arrow shaft.     |                          | 0.23         |

## Axes

The poses can also be represented as coordinate axes.

![Pose array with coordinate axes](../doc/pose_array_axes.png)

| Property | Description | Default |
| --- | --- | --- |
| Axes Radius | Radius of an axis leg. | 0.01 |
| Axes Length | Length of an axis leg. | 0.3 |
