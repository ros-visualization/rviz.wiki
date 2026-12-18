## Markers: Sending Basic Shapes (C++)

- **Note:** This tutorial assumes you are comfortable with using roscpp,
  and have gone through the [ROS Tutorials](ROS/Tutorials).
- **Description:** Shows how to use
  [visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
  messages to send basic shapes (cube, sphere, cylinder, arrow) to rviz.
- **Tutorial Level:** BEGINNER
- **Next Tutorial:**
  [Markers: Points and Lines](tutorial_markers_points_and_lines.md)

### Intro

Unlike other displays, the
[Marker Display](#displaytypesmarker) lets you
visualize data in rviz without rviz knowing anything about interpreting
that data. Instead, primitive objects are sent to the display through
[visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
messages, which let you show things like arrows, boxes, spheres and
lines.

This tutorial will show you how to send the four basic shapes (boxes,
spheres, cylinders, and arrows). We'll create a program that sends out
a new marker every second, replacing the last one with a different
shape.

Note: The
[rviz_visual_tools](https://github.com/PickNikRobotics/rviz_visual_tools)
package offers convenience functions for C++ users.

### Create a Package

Before getting started, let's create a package called
`using_markers`, somewhere in your package path:



```
{#!wiki buildsystem catkin
{{{
catkin_create_pkg using_markers roscpp visualization_msgs
```

 }}}} 

```
{#!wiki buildsystem rosbuild
{{{
roscreate-pkg using_markers roscpp visualization_msgs
```

 }}}}

### Sending Markers

#### The Code

Paste the following into `src/basic_shapes.cpp`:

Source:
[basic_shapes.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/indigo-devel/visualization_marker_tutorials/src/basic_shapes.cpp)



```cpp
/*
 * Copyright (c) 2010, Willow Garage, Inc.
 * All rights reserved.
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions are met:
 *
 *     * Redistributions of source code must retain the above copyright
 *       notice, this list of conditions and the following disclaimer.
 *     * Redistributions in binary form must reproduce the above copyright
 *       notice, this list of conditions and the following disclaimer in the
 *       documentation and/or other materials provided with the distribution.
 *     * Neither the name of the Willow Garage, Inc. nor the names of its
 *       contributors may be used to endorse or promote products derived from
 *       this software without specific prior written permission.
 *
 * THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
 * AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
 * LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
 * CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
 * SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
 * INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
 * CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
 * ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
 * POSSIBILITY OF SUCH DAMAGE.
 */

#include <ros/ros.h>
#include <visualization_msgs/Marker.h>

int main( int argc, char** argv )
{
  ros::init(argc, argv, "basic_shapes");
  ros::NodeHandle n;
  ros::Rate r(1);
  ros::Publisher marker_pub = n.advertise<visualization_msgs::Marker>("visualization_marker", 1);

  // Set our initial shape type to be a cube
  uint32_t shape = visualization_msgs::Marker::CUBE;

  while (ros::ok())
  {
    visualization_msgs::Marker marker;
    // Set the frame ID and timestamp.  See the TF tutorials for information on these.
    marker.header.frame_id = "/my_frame";
    marker.header.stamp = ros::Time::now();

    // Set the namespace and id for this marker.  This serves to create a unique ID
    // Any marker sent with the same namespace and id will overwrite the old one
    marker.ns = "basic_shapes";
    marker.id = 0;

    // Set the marker type.  Initially this is CUBE, and cycles between that and SPHERE, ARROW, and CYLINDER
    marker.type = shape;

    // Set the marker action.  Options are ADD, DELETE, and new in ROS Indigo: 3 (DELETEALL)
    marker.action = visualization_msgs::Marker::ADD;

    // Set the pose of the marker.  This is a full 6DOF pose relative to the frame/time specified in the header
    marker.pose.position.x = 0;
    marker.pose.position.y = 0;
    marker.pose.position.z = 0;
    marker.pose.orientation.x = 0.0;
    marker.pose.orientation.y = 0.0;
    marker.pose.orientation.z = 0.0;
    marker.pose.orientation.w = 1.0;

    // Set the scale of the marker -- 1x1x1 here means 1m on a side
    marker.scale.x = 1.0;
    marker.scale.y = 1.0;
    marker.scale.z = 1.0;

    // Set the color -- be sure to set alpha to something non-zero!
    marker.color.r = 0.0f;
    marker.color.g = 1.0f;
    marker.color.b = 0.0f;
    marker.color.a = 1.0;

    marker.lifetime = ros::Duration();

    // Publish the marker
    while (marker_pub.getNumSubscribers() < 1)
    {
      if (!ros::ok())
      {
        return 0;
      }
      ROS_WARN_ONCE("Please create a subscriber to the marker");
      sleep(1);
    }
    marker_pub.publish(marker);

    // Cycle between different shapes
    switch (shape)
    {
    case visualization_msgs::Marker::CUBE:
      shape = visualization_msgs::Marker::SPHERE;
      break;
    case visualization_msgs::Marker::SPHERE:
      shape = visualization_msgs::Marker::ARROW;
      break;
    case visualization_msgs::Marker::ARROW:
      shape = visualization_msgs::Marker::CYLINDER;
      break;
    case visualization_msgs::Marker::CYLINDER:
      shape = visualization_msgs::Marker::CUBE;
      break;
    }

    r.sleep();
  }
}
```



Now edit the `CMakeLists.txt` file in your `using_markers` package,
and add:



```
{#!wiki buildsystem rosbuild
{{{
rosbuild_add_executable(basic_shapes src/basic_shapes.cpp)
```

 }}}} 

```
{#!wiki buildsystem catkin
{{{
add_executable(basic_shapes src/basic_shapes.cpp)
target_link_libraries(basic_shapes ${catkin_LIBRARIES})
```

 }}}} to the
bottom.

#### The Code Explained

Ok, let's break down the code piece by piece: 

```cpp
#include <ros/ros.h>
#include <visualization_msgs/Marker.h>
```


You should have seen the `ROS` include by now. We also include the
[visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
message definition.



```cpp
int main( int argc, char** argv )
{
  ros::init(argc, argv, "basic_shapes");
  ros::NodeHandle n;
  ros::Rate r(1);
  ros::Publisher marker_pub = n.advertise<visualization_msgs::Marker>("visualization_marker", 1);
```

 This should look familiar. We initialize ROS,
and create a `ros::Publisher` on the `visualization_marker` topic.



```cpp
  uint32_t shape = visualization_msgs::Marker::CUBE;
```

 Here we create an integer to keep track of
what shape we're going to publish. The four types we'll be using here
all use the
[visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
message in the same way, so we can simply switch out the shape type to
demonstrate the four different shapes.



```cpp
  while (ros::ok())
  {
    visualization_msgs::Marker marker;
    // Set the frame ID and timestamp.  See the TF tutorials for information on these.
    marker.header.frame_id = "/my_frame";
    marker.header.stamp = ros::Time::now();
```

 This begins the meat of the program. First we
create a
[visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html),
and begin filling it out. The `header` here is a
[roslib/msg/Header](https://docs.ros.org/en/rolling/p/roslib/msg/Header.html),
which should be familiar if you've done the
[tf](https://index.ros.org/p/tf)
[tutorials](https://index.ros.org/p/tf). We set the `frame_id` member
to `/my_frame` as an example. In a running system this should be the
frame relative to which you want the marker's pose to be interpreted.



```cpp
    marker.ns = "basic_shapes";
    marker.id = 0;
```

 The namespace (`ns`) and `id` are used to
create a unique name for this marker. If a marker message is received
with the same `ns` and `id`, the new marker will replace the old
one.



```cpp
    marker.type = shape;
```

 This `type` field is what specifies the kind
of marker we're sending. The available types are enumerated in the
[visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
message. Here we set the type to our `shape` variable, which will
change every time through the loop.



```cpp
    marker.action = visualization_msgs::Marker::ADD;
```

 The `action` field is what specifies what to
do with the marker. The options are `visualization_msgs::Marker::ADD`
and `visualization_msgs::Marker::DELETE`. `ADD` is something of a
misnomer, it really means "create or modify". A new `action` has
been added to delete all markers in the particular Rviz display,
regardless of ID or namespace. The value is `3` and in future ROS
version the message will change to have value
`visualization_msgs::Marker::DELETEALL`.



```cpp
    marker.pose.position.x = 0;
    marker.pose.position.y = 0;
    marker.pose.position.z = 0;
    marker.pose.orientation.x = 0.0;
    marker.pose.orientation.y = 0.0;
    marker.pose.orientation.z = 0.0;
    marker.pose.orientation.w = 1.0;
```

 Here we set the pose of the marker. The
[geometry_msgs/msg/Pose](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/Pose.html)
message consists of a
[geometry_msgs/msg/Vector3](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/Vector3.html)
to specify the position and a
[geometry_msgs/msg/Quaternion](https://docs.ros.org/en/rolling/p/geometry_msgs/msg/Quaternion.html)
to specify the orientation. Here we set the position to the origin, and
the orientation to the identity orientation (note the 1.0 for `w`).



```cpp
    marker.scale.x = 1.0;
    marker.scale.y = 1.0;
    marker.scale.z = 1.0;
```

 Now we specify the scale of the marker. For
the basic shapes, a scale of 1 in all directions means 1 meter on a
side.



```cpp
    marker.color.r = 0.0f;
    marker.color.g = 1.0f;
    marker.color.b = 0.0f;
    marker.color.a = 1.0;
```

 The color of the marker is specified as a
[std_msgs/msg/ColorRGBA](https://docs.ros.org/en/rolling/p/std_msgs/msg/ColorRGBA.html).
Each member should be between 0 and 1. An alpha (`a`) value of 0 means
completely transparent (invisible), and 1 is completely opaque.



```cpp
    marker.lifetime = ros::Duration();
```

 The `lifetime` field specifies how long this
marker should stick around before being automatically deleted. A value
of `ros::Duration()` means never to auto-delete.

If a new marker message is received before the `lifetime` has been
reached, the `lifetime` will be reset to the value in the new marker
message.



```cpp
    while (marker_pub.getNumSubscribers() < 1)
    {
      if (!ros::ok())
      {
        return 0;
      }
      ROS_WARN_ONCE("Please create a subscriber to the marker");
      sleep(1);
    }
    marker_pub.publish(marker);
```

 We wait for the marker to have a subscriber
and we then publish the marker. Note that you can also use a
[latched publisher](https://index.ros.org/p/rospy) as an alternative to
this code.



```cpp
    switch (shape)
    {
    case visualization_msgs::Marker::CUBE:
      shape = visualization_msgs::Marker::SPHERE;
      break;
    case visualization_msgs::Marker::SPHERE:
      shape = visualization_msgs::Marker::ARROW;
      break;
    case visualization_msgs::Marker::ARROW:
      shape = visualization_msgs::Marker::CYLINDER;
      break;
    case visualization_msgs::Marker::CYLINDER:
      shape = visualization_msgs::Marker::CUBE;
      break;
    }
```

 This code lets us show all four shapes while
just publishing the one marker message. Based on the current shape, we
set what the next shape to publish will be.



```cpp
    r.sleep();
  }
```

 Sleep and loop back to the top.

#### Building the Code

You should be able to build the code with:



```
{#!wiki buildsystem catkin
{{{
$ cd %TOP_DIR_YOUR_CATKIN_WORKSPACE%
$ catkin_make
```

 }}}} 

```
{#!wiki buildsystem rosbuild
{{{
rosmake using_markers
```

 }}}}

#### Running the Code

You should be able to run the code with:



```
rosrun using_markers basic_shapes
```



### Viewing the Markers

Now that you're publishing markers, you need to set rviz up to view
them. First, make sure rviz is built:



```
rosmake rviz
```

 Now, run rviz:



```
rosrun using_markers basic_shapes
rosrun rviz rviz
```

 If you've never used rviz before, please see
the [User's Guide](#userguide) to get you started.



```wiki
The first thing to do, because we don't have any [[tf]] transforms setup, is to set the [[rviz/UserGuide#Frames|Fixed Frames]] to the frame we set the marker to above, `/my_frame`. In order to do so, set the Fixed Frame field to "/my_frame".
```



Next add a [Markers](#displaytypesmarker) display.
Notice that the default topic specified, `visualization_marker`, is
the same as the one being published.

You should now see a marker at the origin that changes shape every
second: ![Basic Shapes](doc/basic_shapes_tutorial.png)

### More Information

For more information on the different types of markers beyond the ones
shown here, please see the
[Markers Display Page](#displaytypesmarker)
