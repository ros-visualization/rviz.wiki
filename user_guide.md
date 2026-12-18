## UserGuide

### Troubleshooting

If you're running into problems and have not seen the answer below, try
the [Troubleshooting Page](troubleshooting.md)

### Install or build rviz

Obviously you don't need both and should prefer the install:

#### Install from debian repository

```
sudo apt-get install ros-one-rviz
```

#### Build from source
1. Download the rviz sources into your ros_workspace.
2. Satisfy any system dependencies: `rosdep install rviz`
3. Build rviz: `catkin build`

### Startup

Source your ROS environment and ensure a running ROS master:

```
source /opt/ros/one/setup.bash
roscore &
```

Then start rviz as follows:
```
rosrun rviz rviz
```

When rviz starts for the first time, you will see an empty window:
![width=100%](doc/initial_startup.png)

The big black thing is the 3D view (empty because there is nothing to
see). On the left is the Displays list, which will show any displays you
have loaded. Right now it just contains the global options and the time
view, which I'll get to later. On the right are some of the other
panels, described below.

### Displays

A display is something that draws something in the 3D world, and likely
has some options available in the displays list. An example is a point
cloud, the robot state, etc.

#### Adding a new display

To add a display, click the Add button at the bottom:

![attachment:add_display_button.png](doc/add_display_button.png)

This will pop up the new display dialog:

![attachment:new_display_dialog.png](doc/new_display_dialog.png)

The list at the top contains the display *type*. The type details what
kind of data this display will visualize. The text box in the middle
gives a description of the selected display type. Finally, you must give
the display a unique name. If you have, for example, two laser scanners
on your robot, you might create two "Laser Scan" displays named
"Laser Base" and "Laser Head".

#### Display Properties

Each display gets its own list of properties. For example:

![attachment:display_properties_example.png](doc/display_properties_example.png)

#### Display Status

**`'New in 0.4`**'

Each display gets its own status to help let you know if everything is
OK or not. The status can be one of 4: **OK**, **Warning**, **Error**
and **Disabled**. The status is indicated in the display's title by the
background color, as well as in the `Status` category that you can see
if the display is expanded:

![attachment:displays_with_all_statuses.png](doc/displays_with_all_statuses.png)

The `Status` category also expands to show specific status
information. This information is different for different displays, and
the messages should be self explanatory.

#### Moving Displays

You can move a display up or down in the list with the arrow buttons to
the right of the Add/Remove buttons:
![attachment:move_display.png](doc/move_display.png)

### Configurations

Different configurations of displays are often useful for different uses
of the visualizer. A configuration useful for a full PR2 is not
necessarily useful for a test cart, for example. To this end, the
visualizer lets you load and save different configurations.

A configuration contains:

- Displays + their properties
- Tool properties
- Camera type + settings for the initial viewpoint



```wiki
Note: With RViz for Groovy the configuration file format has changed, from `.vcg`/INI to `.rviz`/YAML, probably also the internal config mechanism. Unfortunately "the RViz in Groovy is not backwards compatible" ([[http://answers.ros.org/question/53689/rviz-vcg-vs-rviz-fuerte-vs-groovy/|related question]]). So there is no way of opening or converting old .rviz config files in Groovy's RViz.
```



#### 0.4 and above

The global/local configs (referenced below) have been removed, in favor
of a "Recent Configs" menu:

![attachment:recent_configs.png](doc/recent_configs.png)

#### 0.3 and below

There are also some built-in configurations available:

![attachment:global_configs.png](doc/global_configs.png)

If you save a config in the default folder, it will also show up in the
"Local Configs" list:

![attachment:local_configs.png](doc/local_configs.png)

### Views Panel

There are a number of different camera types available in the
visualizer, and the list will grow as time goes on:

![attachment:camera_types.png](doc/camera_types.png)

Camera types consist both of different ways of controlling the camera
and different types of projection (Orthographic vs. Perspective).

#### The different camera types

##### Orbital Camera (default)

The orbital camera simply rotates around a focal point, while always
looking at that point. The focal point is visualized as a small disc
while you're moving the camera:

![width=100%](doc/focal_point.png)

###### Controls

- **Left mouse button**: Click and drag to rotate around the focal
  point.
- **Middle mouse button**: Click and drag to move the focal point in the
  plane formed by the camera's up and right vectors. The distance moved
  depends on the focal point \-- if there is an object on the focal
  point, and you click on top of it, it will stay under your mouse.
- **Right mouse button**: Click and drag to zoom in/out of the focal
  point. Dragging up zooms in, down zooms out.
- **Scrollwheel**: Zoom in/out of the focal point

##### FPS (first-person) Camera

The FPS camera is a first-person camera, so it rotates as if you're
looking with your head.

###### Controls

- **Left mouse button**: Click and drag to rotate. Control-click to pick
  the object under the mouse and look directly at it.
- **Middle mouse button**: Click and drag to move along the plane formed
  by the camera's up and right vectors
- **Right mouse button**: Click and drag to move along the camera's
  forward vector. Dragging up moves forward, down moves backward.
- **Scrollwheel**: Move forward/backward

##### Top-down Orthographic

The top-down orthographic camera always looks down along the Z axis (in
the robot frame), and is an orthographic view which means things do not
get smaller as they get farther away.

###### Controls

- **Left mouse button**: Click and drag to rotate around the Z axis
- **Middle mouse button**: Click and drag to move the camera along the
  XY plane
- **Right mouse button**: Click and drag to zoom the image
- **Scrollwheel**: Zoom the image

##### XY Orbit

Same as the orbital camera, with the focus point restricted to the XY
plane.

###### Controls

See orbital camera.

##### Third Person Follower

The camera maintains a constant viewing angle towards the target frame.
In contrast to XY Orbit the camera turns if the target frame yaws. This
could be handy if you are doing 3D mapping of a hallway with corners for
example.

###### Controls

See orbital camera.

#### Views

The views panel also lets you create different named views, which are
saved and can be switched between. A view consists of a target frame,
camera type and camera pose. You can save a view by clicking the **Save
Current** button.

![attachment:views.png](doc/views.png)

A view consists of:

- View controller type
- View configuration (position, orientation, etc. Possibly different for
  each view controller type.)
- The [Target Frame](#TargetFrame)

Views are saved per user, not in the
[config files](#Configurations).

<a id="Frames"></a>

### Coordinate Frames

rviz uses the [tf](https://index.ros.org/p/tf) transform system for
transforming data from the coordinate frame it arrives in into a global
reference frame. There are two coordinate frames that are important to
know about in the visualizer. Here is a video that explains them both:

[Youtube](https://www.youtube.com/watch?v=nD1Faww4m2c)

<a id="FixedFrame"></a>

#### The Fixed Frame

The more-important of the two frames is the fixed frame. The fixed frame
is the reference frame used to denote the "world" frame. This is
usually the "map", or "world", or something similar, but can also
be, for example, your odometry frame.

If the fixed frame is erroneously set to, say, the base of the robot,
then all the objects the robot has ever seen will appear in front of the
robot, at the position relative to the robot at which they were
detected. For correct results, **the fixed frame should not be moving
relative to the world**.

If you change the fixed frame, all data currently being shown is cleared
rather than re-transformed.

<a id="TargetFrame"></a>

#### The Target Frame

The target frame is the reference frame for the camera view. For
example, if your target frame is the map, you'll see the robot driving
around the map. If your target frame is the base of the robot, the robot
will stay in the same place while everything else moves relative to it.

### Tools

The visualizer has a number of tools you can use on the toolbar:

#### Move Camera (Keyboard shortcut: m)

The **Move Camera** tool is the default tool. When this is selected, the
current View gets to do its thing when you click inside the 3d view.

<a id="Selection"></a>

#### Select (Keyboard shortcut: s)

The **Select** tool allows you to select items being displayed in the 3D
view. It supports single-point selection as well as click/drag box
selection.

![width=100%](doc/selection_highlight.png)
![width=100%](doc/selection_selected.png)

You can add to a selection with the **Shift** key, and remove from the
selection with the **Ctrl** key. If you want to move the camera around
while selecting without switching back to the **Move Camera** tool you
can hold down the **Alt** key.

The **f** key will focus the camera on the current selection.

[Youtube](https://www.youtube.com/watch?v=KGXD-D6GAG8)

#### 2D Nav Goal (Keyboard shortcut: g)

This tool lets you set a goal sent on the "goal" ROS topic. Click on a
location on the ground plane and drag to select the orientation:

![width=100%](doc/set_goal.png)

This tool works with the
[navigation](https://index.ros.org/p/navigation) stack.

#### 2D Pose Estimate (Keyboard shortcut: p)

This tool lets you set an initial pose to seed the localization system
(sent on the "initialpose" ROS topic). Click on a location on the
ground plane and drag to select the orientation:

![width=100%](doc/set_pose.png)

This tool works with the
[navigation](https://index.ros.org/p/navigation) stack.

### Time

The **Time** panel is mostly useful when running in a simulator: it
allows you to see how much [ROS Time](Clock) time has passed, vs. how
much "Wall Clock" (aka real) time has passed.

The time panel also lets you reset the visualizer's internal time state
\-- this causes a reset of all the displays, as well as a reset of
[tf](https://index.ros.org/p/tf)'s internal cache of data.

![width=100%](doc/time.png)

If you are not running in simulation, the time panel is mostly useless.
In most cases it can be closed and you will probably not even notice
(other than having a bit more screen real estate for the rest of rviz).

### Stereo

Rviz can render in 3D stereo if you have a graphics card, monitor, and
glasses that support that. You can read how to set this up
[here](http://wiki.ros.org/rviz/Tutorials/Rviz%20in%20Stereo).

### Plugins

rviz is setup so that new displays can be added through plugins. In
fact, even the built-in displays are loaded through the "default"
plugin. The end result for you, the user, is that there is a way to
load/unload plugins from the UI. (Note that as of
[this commit](http://code.ros.org/lurker/message/20120814.213049.12b192ce.en.html),
all plugins are loaded automatically - there is no more UI.) If you
select the **Plugins->Manage\...** menu item, it will pop up a dialog
letting you manage loading/unloading plugins:

![attachment:manage_plugins.png](doc/manage_plugins.png)

If you unload a plugin which has displays active, they will no longer
display anything, but will keep their settings:

![attachment:unloaded_plugin.png](doc/unloaded_plugin.png)

If you're a programmer and are looking to write a plugin, take a look
at the plugin tutorials:
[Plugins: New Display Type](tutorial_plugins_new_display_type.md)
,
[Plugins: New Dockable Panel](tutorial_plugins_new_dockable_panel.md)
and
[Plugins: New Tool Type](tutorial_plugins_new_tool_type.md)
