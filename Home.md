## Overview

[Youtube](https://www.youtube.com/watch?v=i--Sd4xH9ZE)

## User Documentation

1. [User Guide](user_guide.md)
2. [Troubleshooting](troubleshooting.md)
3. [Built-in Display Types](display_types.md) 
4. [Basic Shapes API Wrapper - rviz_visual_tools](https://github.com/davetcoleman/rviz_visual_tools)

## Tutorials

- [Markers: Sending Basic Shapes (C++)](tutorial_basic_shapes.md):
  Shows how to use
  [visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
  messages to send basic shapes (cube, sphere, cylinder, arrow) to rviz.
- [Markers: Points and Lines (C++)](tutorial_markers_points_and_lines.md):
  Teaches how to use the
  [visualization_msgs/msg/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html)
  message to send points and lines to rviz.
- [Interactive Markers: Getting Started](tutorial_interactive_markers_getting_started.md):
  This tutorial explains what Interactive Marker are and teaches you
  some of the basic concepts.
- [Interactive Markers: Writing a Simple Interactive Marker Server](tutorial_interactive_markers_writing_a_simple_interactive_marker_server.md):
  This tutorial explains how to setup a minimalist server which manages
  a single interactive marker.
- [Interactive Markers: Basic Controls](tutorial_interactive_markers_basic_controls.md):
  This tutorial explains how the basic_controls tutorial code works.
- [Plugins: New Display Type](tutorial_plugins_new_display_type.md):
  How to write a plugin which adds a new display capability to RViz.
- [Plugins: New Dockable Panel](tutorial_plugins_new_dockable_panel.md):
  How to write a plugin which adds a new type of dock-able Panel widget
  to RViz.
- [Plugins: New Tool Type](tutorial_plugins_new_tool_type.md):
  How to write a plugin which adds a new tool to RViz.
- [Librviz: Incorporating RViz into a Custom GUI](tutorial_librviz_incorporating_rviz_into_a_custom_gui.md):
  How to write an application using an RViz visualization widget.
- [Rviz in Stereo](tutorial_rviz_in_stereo.md):
  Teaches how to set up Rviz to render in 3D Stereo.

## API Documentation

### Command Line Options

To see the list of command line options for your RViz release, run the
following command:

```
rosrun rviz rviz --help
```

## Recording Movies

rviz does not have a builtin capability to record movies. You can,
however, use an application like
[GLC](https://github.com/nullkey/glc/wiki) (or
[SimpleScreenRecorder](http://www.maartenbaert.be/simplescreenrecorder))
to do so. The [RecordingOpenGLAppsWithGLC](RecordingOpenGLAppsWithGLC)
page has more information on recording and encoding.

## Report a Bug

[Report a bug or request a feature](https://github.com/ros-visualization/rviz/issues/new).
\[
[View active tickets](https://github.com/ros-visualization/rviz/issues?state=open)
\]
