## Markers: Points and Lines (C++)

- **Note:** This tutorial assumes that you have completed the previous
  tutorials:
  [Markers: Basic Shapes](tutorial_basic_shapes.md).
- **Description:** Teaches how to use the
  [visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
  message to send points and lines to rviz.
- **Tutorial Level:** BEGINNER
- **Next Tutorial:**
  [Interactive Markers: Getting Started](tutorial_interactive_markers_getting_started.md)

### Intro

In the
[Markers: Basic Shapes](tutorial_basic_shapes.md)
you learned how to send simple shapes to rviz using visualization
markers. You can send more than just simple shapes though, and this
tutorial will introduce you to the `POINTS`, `LINE_STRIP` and
`LINE_LIST` marker types. For a full list of types, see the
[Marker Display page](#displaytypesmarker).

### Using Points, Line Strips, and Line Lists

The `POINTS`, `LINE_STRIP` and `LINE_LIST` markers all use the
`points` member of the
[visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
message. The `POINTS` type places a point at each point added. The
`LINE_STRIP` type uses each point as a vertex in a connected set of
lines, where point 0 is connected to point 1, 1 to 2, 2 to 3, etc. The
`LINE_LIST` type creates unconnected lines out of each pair of points,
i.e. point 0 to 1, 2 to 3, etc.

Anyway, let's get to the code:

#### The Code

Source:
[points_and_lines.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/indigo-devel/visualization_marker_tutorials/src/points_and_lines.cpp)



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

#include <cmath>

int main( int argc, char** argv )
{
  ros::init(argc, argv, "points_and_lines");
  ros::NodeHandle n;
  ros::Publisher marker_pub = n.advertise<visualization_msgs::Marker>("visualization_marker", 10);

  ros::Rate r(30);

  float f = 0.0;
  while (ros::ok())
  {
    visualization_msgs::Marker points, line_strip, line_list;
    points.header.frame_id = line_strip.header.frame_id = line_list.header.frame_id = "/my_frame";
    points.header.stamp = line_strip.header.stamp = line_list.header.stamp = ros::Time::now();
    points.ns = line_strip.ns = line_list.ns = "points_and_lines";
    points.action = line_strip.action = line_list.action = visualization_msgs::Marker::ADD;
    points.pose.orientation.w = line_strip.pose.orientation.w = line_list.pose.orientation.w = 1.0;

    points.id = 0;
    line_strip.id = 1;
    line_list.id = 2;

    points.type = visualization_msgs::Marker::POINTS;
    line_strip.type = visualization_msgs::Marker::LINE_STRIP;
    line_list.type = visualization_msgs::Marker::LINE_LIST;

    // POINTS markers use x and y scale for width/height respectively
    points.scale.x = 0.2;
    points.scale.y = 0.2;

    // LINE_STRIP/LINE_LIST markers use only the x component of scale, for the line width
    line_strip.scale.x = 0.1;
    line_list.scale.x = 0.1;

    // Points are green
    points.color.g = 1.0f;
    points.color.a = 1.0;

    // Line strip is blue
    line_strip.color.b = 1.0;
    line_strip.color.a = 1.0;

    // Line list is red
    line_list.color.r = 1.0;
    line_list.color.a = 1.0;

    // Create the vertices for the points and lines
    for (uint32_t i = 0; i < 100; ++i)
    {
      float y = 5 * sin(f + i / 100.0f * 2 * M_PI);
      float z = 5 * cos(f + i / 100.0f * 2 * M_PI);

      geometry_msgs::Point p;
      p.x = (int32_t)i - 50;
      p.y = y;
      p.z = z;

      points.points.push_back(p);
      line_strip.points.push_back(p);

      // The line list needs two points for each line
      line_list.points.push_back(p);
      p.z += 1.0;
      line_list.points.push_back(p);
    }

    marker_pub.publish(points);
    marker_pub.publish(line_strip);
    marker_pub.publish(line_list);

    r.sleep();

    f += 0.04;
  }
}
```



#### The Code Explained

Now let's break down the code, skipping things that were explained in
the previous tutorial. The overall effect created is a rotating helix
with lines sticking upwards from each vertex.



```cpp
    visualization_msgs::Marker points, line_strip, line_list;
    points.header.frame_id = line_strip.header.frame_id = line_list.header.frame_id = "/my_frame";
    points.header.stamp = line_strip.header.stamp = line_list.header.stamp = ros::Time::now();
    points.ns = line_strip.ns = line_list.ns = "points_and_lines";
    points.action = line_strip.action = line_list.action = visualization_msgs::Marker::ADD;
    points.pose.orientation.w = line_strip.pose.orientation.w = line_list.pose.orientation.w = 1.0;
```



Here we create three
[visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
messages and initialize all of their shared data. We take advantage of
the fact that message members default to 0 and only set the `w` member
of the pose.



```cpp
    points.id = 0;
    line_strip.id = 1;
    line_list.id = 2;
```



We assign three different ids to the three markers. The use of the
`points_and_lines` namespace ensures they won't collide with other
broadcasters.



```cpp
    points.type = visualization_msgs::Marker::POINTS;
    line_strip.type = visualization_msgs::Marker::LINE_STRIP;
    line_list.type = visualization_msgs::Marker::LINE_LIST;
```



Here we set the marker types to `POINTS`, `LINE_STRIP` and
`LINE_LIST`.



```cpp
    // POINTS markers use x and y scale for width/height respectively
    points.scale.x = 0.2;
    points.scale.y = 0.2;

    // LINE_STRIP/LINE_LIST markers use only the x component of scale, for the line width
    line_strip.scale.x = 0.1;
    line_list.scale.x = 0.1;
```



The `scale` member means different things for these marker types. The
`POINTS` marker uses the `x` and `y` members for width and height
respectively, while the `LINE_STRIP` and `LINE_LIST` markers only
use the `x` component, which defines the line width. Scale values are
in meters.



```cpp
    // Points are green
    points.color.g = 1.0f;
    points.color.a = 1.0;

    // Line strip is blue
    line_strip.color.b = 1.0;
    line_strip.color.a = 1.0;

    // Line list is red
    line_list.color.r = 1.0;
    line_list.color.a = 1.0;
```



Here we set the points to green, the line strip to blue, and the line
list to red.



```cpp
    // Create the vertices for the points and lines
    for (uint32_t i = 0; i < 100; ++i)
    {
      float y = 5 * sin(f + i / 100.0f * 2 * M_PI);
      float z = 5 * cos(f + i / 100.0f * 2 * M_PI);

      geometry_msgs::Point p;
      p.x = (int32_t)i - 50;
      p.y = y;
      p.z = z;

      points.points.push_back(p);
      line_strip.points.push_back(p);

      // The line list needs two points for each line
      line_list.points.push_back(p);
      p.z += 1.0;
      line_list.points.push_back(p);
    }
```



We use sine and cosine to generate a helix. The `POINTS` and
`LINE_STRIP` markers both require only a point for each vertex, while
the `LINE_LIST` marker requires 2.

#### Viewing the Markers

Set up rviz the same way you did in the last tutorial, which is as
follows:

Edit the `CMakeLists.txt` file in your `using_markers` package, and
add to the bottom:



```
{#!wiki buildsystem rosbuild
{{{
rosbuild_add_executable(points_and_lines src/points_and_lines.cpp)
```

 Then, 

```
$ rosmake using_markers
```

 }}}}


```
{#!wiki buildsystem catkin
{{{
add_executable(points_and_lines src/points_and_lines.cpp)
target_link_libraries(points_and_lines ${catkin_LIBRARIES})
```

 Then, 

```
$ catkin_make
```

 }}}} Then,



```
$ rosrun rviz rviz &
$ rosrun using_markers points_and_lines
```

 You should see a rotating helix that looks
something like this:

![Basic Shapes](doc/points_and_lines_marker_tutorial.png)

### Next Steps

The [Marker Display page](#displaytypesmarker) has
a list of all the markers and options supported by rviz. Try out some of
the other markers!
