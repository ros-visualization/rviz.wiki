# Point

The **Point** display shows a [geometry_msgs/PointStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PointStamped.html) message as a sphere.

![Point display](../doc/Point.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
| Color | Color of the point. | RGB values from 0 to 255 | (255, 25, 0) |
| Alpha | Transparency of the sphere. | 0-1 | 1 |
| Radius | Radius of the sphere, in meters. | 0.0001+ | 0.1 |
