# Built-in Display Types

| Name | Description | Messages Used |
| --- | --- | --- |
| [Axes](display_types/Axes.md) | Displays a set of Axes | |
| [Effort](display_types/Effort.md) | Shows the effort being put into each revolute joint of a robot. | [sensor_msgs/JointState](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/JointState.html) |
| [Camera](display_types/Camera.md) | Creates a new rendering window from the perspective of a camera, and overlays the image on top of it. | [sensor_msgs/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html), [sensor_msgs/CameraInfo](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/CameraInfo.html) |
| [Grid](display_types/Grid.md) | Displays a 2D or 3D grid along a plane | |
| [Grid Cells](display_types/GridCells.md) | Draws cells from a grid, usually obstacles from a costmap from the [navigation](https://wiki.ros.org/navigation) stack. | [nav_msgs/GridCells](https://docs.ros.org/en/rolling/p/nav_msgs/msg/GridCells.html) |
| [Image](display_types/Image.md) | Creates a new rendering window with an Image. Unlike the Camera display, this display does not use a CameraInfo. *Version: Diamondback+* | [sensor_msgs/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html) |
| [InteractiveMarker](display_types/InteractiveMarker.md) | Displays 3D objects from one or multiple Interactive Marker servers and allows mouse interaction with them. *Version: Electric+* | [visualization_msgs/InteractiveMarker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html) |
| [Laser Scan](display_types/LaserScan.md) | Shows data from a laser scan, with different options for rendering modes, accumulation, etc. | [sensor_msgs/LaserScan](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/LaserScan.html) |
| [Map](display_types/Map.md) | Displays a map on the ground plane. | [nav_msgs/OccupancyGrid](https://docs.ros.org/en/rolling/p/nav_msgs/msg/OccupancyGrid.html) |
| [Markers](display_types/Marker.md) | Allows programmers to display arbitrary primitive shapes through a topic | [visualization_msgs/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html), [visualization_msgs/MarkerArray](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/MarkerArray.html) |
| [Path](display_types/Path.md) | Shows a path from the [navigation](https://wiki.ros.org/navigation) stack. | [nav_msgs/Path](https://docs.ros.org/en/rolling/p/nav_msgs/msg/Path.html) |
| [Point](display_types/Point.md) | Draws a point as a small sphere. | [geometry_msgs/PointStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PointStamped.html) |
| [Pose](display_types/Pose.md) | Draws a pose as either an arrow or axes. | [geometry_msgs/PoseStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PoseStamped.html) |
| [Pose Array](display_types/PoseArray.md) | Draws a "cloud" of arrows, one for each pose in a pose array | [geometry_msgs/PoseArray](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PoseArray.html) |
| [Point Cloud(2)](display_types/PointCloud.md) | Shows data from a point cloud, with different options for rendering modes, accumulation, etc. | [sensor_msgs/PointCloud](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/PointCloud.html), [sensor_msgs/PointCloud2](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/PointCloud2.html) |
| [Polygon](display_types/Polygon.md) | Draws the outline of a polygon as lines. | [geometry_msgs/Polygon](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/Polygon.html) |
| [Odometry](display_types/Odometry.md) | Accumulates odometry poses from over time. | [nav_msgs/Odometry](https://docs.ros.org/en/rolling/p/nav_msgs/msg/Odometry.html) |
| [Range](display_types/Range.md) | Displays cones representing range measurements from sonar or IR range sensors. *Version: Electric+* | [sensor_msgs/Range](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Range.html) |
| [RobotModel](display_types/RobotModel.md) | Shows a visual representation of a robot in the correct pose (as defined by the current TF transforms). | |
| [TF](display_types/TF.md) | Displays the [tf](https://wiki.ros.org/tf) transform hierarchy. | |
| [Wrench](display_types/Wrench.md) | Draws a wrench as arrow (force) and arrow + circle (torque) | [geometry_msgs/WrenchStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/WrenchStamped.html) |
| [Twist](display_types/Twist.md) | Draws a twist as arrow (linear) and arrow + circle (angular) | [geometry_msgs/TwistStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/TwistStamped.html) |
| [Oculus](https://wiki.ros.org/oculus_rviz_plugins) | Renders the RViz scene to an Oculus headset | |
