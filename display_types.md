# Built-in Display Types

| Name | Description | Messages Used |
| --- | --- | --- |
| [Axes](Axes) | Displays a set of Axes | |
| [Effort](Effort) | Shows the effort being put into each revolute joint of a robot. | [sensor_msgs/JointState](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/JointState.html) |
| [Camera](Camera) | Creates a new rendering window from the perspective of a camera, and overlays the image on top of it. | [sensor_msgs/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html), [sensor_msgs/CameraInfo](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/CameraInfo.html) |
| [Grid](Grid) | Displays a 2D or 3D grid along a plane | |
| [Grid Cells](GridCells) | Draws cells from a grid, usually obstacles from a costmap from the [navigation](https://wiki.ros.org/navigation) stack. | [nav_msgs/GridCells](https://docs.ros.org/en/rolling/p/nav_msgs/msg/GridCells.html) |
| [Image](Image) | Creates a new rendering window with an Image. Unlike the Camera display, this display does not use a CameraInfo. *Version: Diamondback+* | [sensor_msgs/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html) |
| [InteractiveMarker](InteractiveMarker) | Displays 3D objects from one or multiple Interactive Marker servers and allows mouse interaction with them. *Version: Electric+* | [visualization_msgs/InteractiveMarker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html) |
| [Laser Scan](LaserScan) | Shows data from a laser scan, with different options for rendering modes, accumulation, etc. | [sensor_msgs/LaserScan](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/LaserScan.html) |
| [Map](Map) | Displays a map on the ground plane. | [nav_msgs/OccupancyGrid](https://docs.ros.org/en/rolling/p/nav_msgs/msg/OccupancyGrid.html) |
| [Markers](Marker) | Allows programmers to display arbitrary primitive shapes through a topic | [visualization_msgs/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html), [visualization_msgs/MarkerArray](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/MarkerArray.html) |
| [Path](Path) | Shows a path from the [navigation](https://wiki.ros.org/navigation) stack. | [nav_msgs/Path](https://docs.ros.org/en/rolling/p/nav_msgs/msg/Path.html) |
| [Point](Point) | Draws a point as a small sphere. | [geometry_msgs/PointStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PointStamped.html) |
| [Pose](Pose) | Draws a pose as either an arrow or axes. | [geometry_msgs/PoseStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PoseStamped.html) |
| [Pose Array](PoseArray) | Draws a "cloud" of arrows, one for each pose in a pose array | [geometry_msgs/PoseArray](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/PoseArray.html) |
| [Point Cloud(2)](PointCloud) | Shows data from a point cloud, with different options for rendering modes, accumulation, etc. | [sensor_msgs/PointCloud](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/PointCloud.html), [sensor_msgs/PointCloud2](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/PointCloud2.html) |
| [Polygon](Polygon) | Draws the outline of a polygon as lines. | [geometry_msgs/Polygon](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/Polygon.html) |
| [Odometry](Odometry) | Accumulates odometry poses from over time. | [nav_msgs/Odometry](https://docs.ros.org/en/rolling/p/nav_msgs/msg/Odometry.html) |
| [Range](Range) | Displays cones representing range measurements from sonar or IR range sensors. *Version: Electric+* | [sensor_msgs/Range](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Range.html) |
| [RobotModel](RobotModel) | Shows a visual representation of a robot in the correct pose (as defined by the current TF transforms). | |
| [TF](TF) | Displays the [tf](https://wiki.ros.org/tf) transform hierarchy. | |
| [Wrench](Wrench) | Draws a wrench as arrow (force) and arrow + circle (torque) | [geometry_msgs/WrenchStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/WrenchStamped.html) |
| [Twist](Twist) | Draws a twist as arrow (linear) and arrow + circle (angular) | [geometry_msgs/TwistStamped](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/TwistStamped.html) |
| [Oculus](https://wiki.ros.org/oculus_rviz_plugins) | Renders the RViz scene to an Oculus headset | |
