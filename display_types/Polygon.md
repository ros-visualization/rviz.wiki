# Polygon

The **Polygon** display shows a [geometry_msgs/PolygonStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PolygonStamped.html) message as a line strip, reconnecting the last point to the first.

![Polygon display](../doc/Polygon.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Color | Color of the line strip. | RGB values from 0 to 255 | (25, 255, 0) |
| Alpha | Transparency of the line strip. | 0-1 | 1 |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
