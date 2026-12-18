# Grid Cells

The **GridCells** display shows a [nav_msgs/GridCells](https://docs.ros.org/en/rolling/p/nav_msgs/msg/GridCells.html) message as upward-facing billboards.

![GridCells display](../doc/GridCells.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Color | Color of the cells. | RGB values from 0 to 255 | (25, 255, 0) |
| Alpha | Transparency of the cells. | 0-1 | 1 |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
