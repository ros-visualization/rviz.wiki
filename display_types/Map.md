# Map

The **Map** display shows a [nav_msgs/OccupancyGrid](https://docs.ros.org/en/rolling/p/nav_msgs/msg/OccupancyGrid.html) message. It interprets occupancy values in the same way as the navigation stack: 100 is black (occupied), 0 is white (unoccupied), and other values are gray (unknown).

![Map display](../doc/Map.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |
| Alpha | Transparency of the map. | 0-1 | 1 |
| Request Frequency | How often to re-request the map, in seconds. Zero disables re-requesting. | 0+ | 0 |
