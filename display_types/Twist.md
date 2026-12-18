# Twist

The **Twist** display shows a [geometry_msgs/TwistStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/TwistStamped.html) message as an arrow for its linear component and an arrow with circles for its angular component. Its rendering is similar to the [Wrench](Wrench.md) display.

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
| Linear Color | Color of the linear arrow. | RGB values from 0 to 255 | (204, 51, 51) |
| Angular Color | Color of the angular arrow. | RGB values from 0 to 255 | (204, 204, 51) |
| Alpha | Opacity of the arrows; 1 is opaque and 0 is transparent. | 0-1 | 1 |
| Arrow Scale | Scale of arrows. | 0.0001+ | 1 |
| Arrow Width | Width of arrows, in meters. | 0.0001+ | 1 |
