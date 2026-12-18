## Interactive Markers: Basic Controls

- **Note:** This tutorial assumes that you have completed the previous
  tutorials: [ROS Tutorials](ROS/Tutorials).
- **Description:** This tutorial explains how the basic_controls
  tutorial code works.
- **Tutorial Level:** BEGINNER
- **Next Tutorial:**
  [Plugins: New Display Type](tutorial_plugins_new_display_type.md)

### The basic_controls tutorial explained

![The basic_controls tutorial showing in RViz](doc/im_tutorials.png)

This tutorial shows you most of the common options you have for
designing interactive markers. The node providing will print all
feedback it gets from RViz on the command line.

All interactive markers contain a grey box, which in most cases will do
nothing more than move together with the rest of the controls. It will
show you how the coordinate frame of the Interactive Marker moves.

### Simple 6-DOF control

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/6dof.png)

This shows how to control all 6 degrees of freedom using 6 separate
controls. Use the rings to rotate and the arrows to move the structure.

### Simple 6-DOF control (fixed orientation)

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/6dof2.png)

Identical to the 6-DOF control, with the exception that the orientation
of the controls will stay fixed, independent of the orientation of the
frame being controlled.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
Marker makeBox( InteractiveMarker &msg )
{
  Marker marker;

  marker.type = Marker::CUBE;
  marker.scale.x = msg.scale * 0.45;
  marker.scale.y = msg.scale * 0.45;
  marker.scale.z = msg.scale * 0.45;
  marker.color.r = 0.5;
  marker.color.g = 0.5;
  marker.color.b = 0.5;
  marker.color.a = 1.0;

  return marker;
}

InteractiveMarkerControl& makeBoxControl( InteractiveMarker &msg )
{
  InteractiveMarkerControl control;
  control.always_visible = true;
  control.markers.push_back( makeBox(msg) );
  msg.controls.push_back( control );

  return msg.controls.back();
}
```



Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void make6DofMarker( bool fixed, unsigned int interaction_mode, const tf::Vector3& position, bool show_6dof )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "simple_6dof";
  int_marker.description = "Simple 6-DOF Control";

  // insert a box
  makeBoxControl(int_marker);
  int_marker.controls[0].interaction_mode = interaction_mode;

  InteractiveMarkerControl control;

  if ( fixed )
  {
    int_marker.name += "_fixed";
    int_marker.description += "\n(fixed orientation)";
    control.orientation_mode = InteractiveMarkerControl::FIXED;
  }

  if (interaction_mode != visualization_msgs::InteractiveMarkerControl::NONE)
  {
      std::string mode_text;
      if( interaction_mode == visualization_msgs::InteractiveMarkerControl::MOVE_3D )         mode_text = "MOVE_3D";
      if( interaction_mode == visualization_msgs::InteractiveMarkerControl::ROTATE_3D )       mode_text = "ROTATE_3D";
      if( interaction_mode == visualization_msgs::InteractiveMarkerControl::MOVE_ROTATE_3D )  mode_text = "MOVE_ROTATE_3D";
      int_marker.name += "_" + mode_text;
      int_marker.description = std::string("3D Control") + (show_6dof ? " + 6-DOF controls" : "") + "\n" + mode_text;
  }

  if(show_6dof)
  {
    control.orientation.w = 1;
    control.orientation.x = 1;
    control.orientation.y = 0;
    control.orientation.z = 0;
    control.name = "rotate_x";
    control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
    int_marker.controls.push_back(control);
    control.name = "move_x";
    control.interaction_mode = InteractiveMarkerControl::MOVE_AXIS;
    int_marker.controls.push_back(control);

    control.orientation.w = 1;
    control.orientation.x = 0;
    control.orientation.y = 1;
    control.orientation.z = 0;
    control.name = "rotate_z";
    control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
    int_marker.controls.push_back(control);
    control.name = "move_z";
    control.interaction_mode = InteractiveMarkerControl::MOVE_AXIS;
    int_marker.controls.push_back(control);

    control.orientation.w = 1;
    control.orientation.x = 0;
    control.orientation.y = 0;
    control.orientation.z = 1;
    control.name = "rotate_y";
    control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
    int_marker.controls.push_back(control);
    control.name = "move_y";
    control.interaction_mode = InteractiveMarkerControl::MOVE_AXIS;
    int_marker.controls.push_back(control);
  }

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
  if (interaction_mode != visualization_msgs::InteractiveMarkerControl::NONE)
    menu_handler.apply( *server, int_marker.name );
}
```



The code section above shows how to construct the first two interactive
markers. After adding the grey box, 6 controls for each degree of
freedom are added. No markers are added to these controls, which will
result in RViz creating a set of colored rings and arrows as a default
visualization.

The only difference between the two is that in the second case, the
orientation mode is set to `InteractiveMarkerControl::FIXED`, while in
the first it is left at its default value, which is
`InteractiveMarkerControl::INHERIT`.

Note that the 3D controls (shown lower in this list) are constructed
using this function as well. For the simple 6-DOF controls shown above,
the block under `if(interaction_mode !=
InteractiveMarkerControl::NONE)` is ignored.

**NOTE:** The orientations in the above code snippet can be confusing.
If you compute the rotation matrices corresponding to each of the
quaternions, you can verify that the specified orientation is correct.

### 3D Controls

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/move_rotate_3D.png)

These new marker types support various kinds of 3D motion with a mouse.

- MOVE_3D: Drawn as a box-marker in the tutorial, this interaction mode
  allows 3D translation of the marker (in the camera plane by default,
  and into/out-of the camera while holding shift).
- ROTATE_3D: Drawn as a box marker in this tutorial, this interacton
  mode allows 3D rotation of the marker (about the camera plane's
  vertical and horizontal axes by default, and about the axis
  perpendicular to the camera plane while holding shift).
- MOVE_ROTATE_3D: This interaction mode is the union of MOVE_3D
  (default) and ROTATE_3D (while holding ctrl). An interactive marker
  can have multiple redundant control types; in this tutorial, the box
  is a 3D control yet the marker also has a simple set of 6-DOF
  rings-and-arrows.

It is possible to write an Rviz plugin that allows 3D grabbing of these
markers using a 6D input device such as a Phantom Omni or Razer Hydra.
See <http://www.ros.org/wiki/interaction_cursor_rviz>.

### 6-DOF (Arbitrary Axes)

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/random_dof.png)

Shows that controls are not limited to the unit axes but can work on any
arbitrary orientation.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makeRandomDofMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "6dof_random_axes";
  int_marker.description = "6-DOF\n(Arbitrary Axes)";

  makeBoxControl(int_marker);

  InteractiveMarkerControl control;

  for ( int i=0; i<3; i++ )
  {
    control.orientation.w = rand(-1,1);
    control.orientation.x = rand(-1,1);
    control.orientation.y = rand(-1,1);
    control.orientation.z = rand(-1,1);
    control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
    int_marker.controls.push_back(control);
    control.interaction_mode = InteractiveMarkerControl::MOVE_AXIS;
    int_marker.controls.push_back(control);
  }

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
}
```



The controls in this example are created by assigning random values to
the quaternions which determine the orientation of each control. RViz
will normalize these quaternions, so you don't have to worry about it
when creating an interactive marker.

### View-Facing 6-DOF

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/view_facing.png)

This interactive marker can move and rotate in all directions. In
contrast to the previous examples, it does that using only two controls.
The outer ring rotates along the view axis of the camera in RViz. The
box moves in the camera plane, although it is not visually aligned with
the camera coordinate frame.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makeViewFacingMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "view_facing";
  int_marker.description = "View Facing 6-DOF";

  InteractiveMarkerControl control;

  // make a control that rotates around the view axis
  control.orientation_mode = InteractiveMarkerControl::VIEW_FACING;
  control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
  control.orientation.w = 1;
  control.name = "rotate";

  int_marker.controls.push_back(control);

  // create a box in the center which should not be view facing,
  // but move in the camera plane.
  control.orientation_mode = InteractiveMarkerControl::VIEW_FACING;
  control.interaction_mode = InteractiveMarkerControl::MOVE_PLANE;
  control.independent_marker_orientation = true;
  control.name = "move";

  control.markers.push_back( makeBox(int_marker) );
  control.always_visible = true;

  int_marker.controls.push_back(control);

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
}
```



### Quadrocopter

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/quadrocopter.png)

This interactive marker has a constrained set of 4 degrees of freedom.
It can rotate around the z axis and move in all 3 dimensions. It it
realized using two controls: the green ring moves in the y-z plane and
rotates around the z-axis, while the two additional arrows move along z.

Click and drag the green ring to see how the combined movement and
rotation works: If the mouse cursor stays close to the ring, it will
only rotate. Once you move it further away, it will start following the
mouse.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makeQuadrocopterMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "quadrocopter";
  int_marker.description = "Quadrocopter";

  makeBoxControl(int_marker);

  InteractiveMarkerControl control;

  control.orientation.w = 1;
  control.orientation.x = 0;
  control.orientation.y = 1;
  control.orientation.z = 0;
  control.interaction_mode = InteractiveMarkerControl::MOVE_ROTATE;
  int_marker.controls.push_back(control);
  control.interaction_mode = InteractiveMarkerControl::MOVE_AXIS;
  int_marker.controls.push_back(control);

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
}
```



The creation of the interactive marker is analogous to the previous
examples, just that the interaction mode for one of the controls is set
to MOVE_ROTATE.

### Chess Piece

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/chess_piece.png)

Click and drag the box or the surrounding Ring to move it in the x-y
plane. Once you let go of the mouse button, it will snap to one of the
grid fields. The way this works is that the basic_controls server
running outside of RViz will set the pose of the Interactive Marker to a
new value when it receives the pose from RViz. RViz will apply the
update once you stop dragging it.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makeChessPieceMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "chess_piece";
  int_marker.description = "Chess Piece\n(2D Move + Alignment)";

  InteractiveMarkerControl control;

  control.orientation.w = 1;
  control.orientation.x = 0;
  control.orientation.y = 1;
  control.orientation.z = 0;
  control.interaction_mode = InteractiveMarkerControl::MOVE_PLANE;
  int_marker.controls.push_back(control);

  // make a box which also moves in the plane
  control.markers.push_back( makeBox(int_marker) );
  control.always_visible = true;
  int_marker.controls.push_back(control);

  // we want to use our special callback function
  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);

  // set different callback for POSE_UPDATE feedback
  server->setCallback(int_marker.name, &alignMarker, visualization_msgs::InteractiveMarkerFeedback::POSE_UPDATE );
}
```



The major difference to the previous example is that an additional
feedback function is specified, which will be called instead of
**`processFeedback()`** when the pose of the marker gets updated. This
function modifies the pose of the marker and sends it back to RViz:

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void alignMarker( const visualization_msgs::InteractiveMarkerFeedbackConstPtr &feedback )
{
  geometry_msgs::Pose pose = feedback->pose;

  pose.position.x = round(pose.position.x-0.5)+0.5;
  pose.position.y = round(pose.position.y-0.5)+0.5;

  ROS_INFO_STREAM( feedback->marker_name << ":"
      << " aligning position = "
      << feedback->pose.position.x
      << ", " << feedback->pose.position.y
      << ", " << feedback->pose.position.z
      << " to "
      << pose.position.x
      << ", " << pose.position.y
      << ", " << pose.position.z );

  server->setPose( feedback->marker_name, pose );
  server->applyChanges();
}
```



### Pan / Tilt

![The structure of an \[\[https://docs.ros.org/en/rolling/p/visualization_msgs/msg/InteractiveMarker.html\|visualization_msgs/msg/InteractiveMarker\]\] message](doc/pan_tilt.png)

This example shows that you can combine frame aligned and
fixed-orientation controls in one Interactive Marker. The Pan control
will always stay in place, while the tilt control will rotate.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makePanTiltMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "pan_tilt";
  int_marker.description = "Pan / Tilt";

  makeBoxControl(int_marker);

  InteractiveMarkerControl control;

  control.orientation.w = 1;
  control.orientation.x = 0;
  control.orientation.y = 1;
  control.orientation.z = 0;
  control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
  control.orientation_mode = InteractiveMarkerControl::FIXED;
  int_marker.controls.push_back(control);

  control.orientation.w = 1;
  control.orientation.x = 0;
  control.orientation.y = 0;
  control.orientation.z = 1;
  control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
  control.orientation_mode = InteractiveMarkerControl::INHERIT;
  int_marker.controls.push_back(control);

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
}
```



### Context Menu

This example shows how to attach a simple-static menu to an interactive
marker. If you do not specify a custom marker for visualization (as in
the case of the grey box), RViz will create a text marker floating above
the Interactive Marker, which will enables you to open the context menu.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makeMenuMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "context_menu";
  int_marker.description = "Context Menu\n(Right Click)";

  InteractiveMarkerControl control;

  control.interaction_mode = InteractiveMarkerControl::MENU;
  control.name = "menu_only_control";

  Marker marker = makeBox( int_marker );
  control.markers.push_back( marker );
  control.always_visible = true;
  int_marker.controls.push_back(control);

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
  menu_handler.apply( *server, int_marker.name );
}
```



### Button

Button controls behave almost exactly like the Menu control in the
previous example. You can use this type to indicate to the user that a
left-click is the desired mode of interaction. RViz will use a different
mouse cursor for this type of control (ROS Groovy and above).

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makeButtonMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "base_link";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "button";
  int_marker.description = "Button\n(Left Click)";

  InteractiveMarkerControl control;

  control.interaction_mode = InteractiveMarkerControl::BUTTON;
  control.name = "button_control";

  Marker marker = makeBox( int_marker );
  control.markers.push_back( marker );
  control.always_visible = true;
  int_marker.controls.push_back(control);

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
}
```



### Marker attached to a moving frame

This example shows what happens if you click on a marker that is
attached to a frame which moves relative to the fixed frame specified in
RViz. Click on the box to move and on the ring to rotate. As the
containing frame moves, the marker will continue moving relative to your
mouse even if you are holding it. The interactive marker header's stamp
must be ros::Time(0) (as it is by default if not set), so that rviz will
take the most recent tf frames to transform it.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void makeMovingMarker( const tf::Vector3& position )
{
  InteractiveMarker int_marker;
  int_marker.header.frame_id = "moving_frame";
  tf::pointTFToMsg(position, int_marker.pose.position);
  int_marker.scale = 1;

  int_marker.name = "moving";
  int_marker.description = "Marker Attached to a\nMoving Frame";

  InteractiveMarkerControl control;

  control.orientation.w = 1;
  control.orientation.x = 1;
  control.orientation.y = 0;
  control.orientation.z = 0;
  control.interaction_mode = InteractiveMarkerControl::ROTATE_AXIS;
  int_marker.controls.push_back(control);

  control.interaction_mode = InteractiveMarkerControl::MOVE_PLANE;
  control.always_visible = true;
  control.markers.push_back( makeBox(int_marker) );
  int_marker.controls.push_back(control);

  server->insert(int_marker);
  server->setCallback(int_marker.name, &processFeedback);
}
```



### The surrounding code

To setup the server node, all that is needed is to create an instance of
**`InteractiveMarkerServer`** and pass all `InteractiveMarker`
messages to that object.

Note that you have to call **`applyChanges()`** after you have added,
updated or removed interactive markers, their pose, menus or feedback
functions. This will cause the `InteractiveMarkerServer` to apply all
scheduled changes to its internal state and send an update message to
all connected clients. This is done to make it possible to maintain a
coherent state and minimize data traffic between the server and its
clients.

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
boost::shared_ptr<interactive_markers::InteractiveMarkerServer> server;
interactive_markers::MenuHandler menu_handler;
```

 Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
int main(int argc, char** argv)
{
  ros::init(argc, argv, "basic_controls");
  ros::NodeHandle n;

  // create a timer to update the published transforms
  ros::Timer frame_timer = n.createTimer(ros::Duration(0.01), frameCallback);

  server.reset( new interactive_markers::InteractiveMarkerServer("basic_controls","",false) );

  ros::Duration(0.1).sleep();

  menu_handler.insert( "First Entry", &processFeedback );
  menu_handler.insert( "Second Entry", &processFeedback );
  interactive_markers::MenuHandler::EntryHandle sub_menu_handle = menu_handler.insert( "Submenu" );
  menu_handler.insert( sub_menu_handle, "First Entry", &processFeedback );
  menu_handler.insert( sub_menu_handle, "Second Entry", &processFeedback );

  tf::Vector3 position;
  position = tf::Vector3(-3, 3, 0);
  make6DofMarker( false, visualization_msgs::InteractiveMarkerControl::NONE, position, true );
  position = tf::Vector3( 0, 3, 0);
  make6DofMarker( true, visualization_msgs::InteractiveMarkerControl::NONE, position, true );
  position = tf::Vector3( 3, 3, 0);
  makeRandomDofMarker( position );
  position = tf::Vector3(-3, 0, 0);
  make6DofMarker( false, visualization_msgs::InteractiveMarkerControl::ROTATE_3D, position, false );
  position = tf::Vector3( 0, 0, 0);
  make6DofMarker( false, visualization_msgs::InteractiveMarkerControl::MOVE_ROTATE_3D, position, true );
  position = tf::Vector3( 3, 0, 0);
  make6DofMarker( false, visualization_msgs::InteractiveMarkerControl::MOVE_3D, position, false );
  position = tf::Vector3(-3,-3, 0);
  makeViewFacingMarker( position );
  position = tf::Vector3( 0,-3, 0);
  makeQuadrocopterMarker( position );
  position = tf::Vector3( 3,-3, 0);
  makeChessPieceMarker( position );
  position = tf::Vector3(-3,-6, 0);
  makePanTiltMarker( position );
  position = tf::Vector3( 0,-6, 0);
  makeMovingMarker( position );
  position = tf::Vector3( 3,-6, 0);
  makeMenuMarker( position );
  position = tf::Vector3( 0,-9, 0);
  makeButtonMarker( position );

  server->applyChanges();

  ros::spin();

  server.reset();
}
```



A timer is set up to update the [tf](https://index.ros.org/p/tf)
transformation between `base_link` and `moving_frame`, which is done
in **`frameCallback()`**:

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void frameCallback(const ros::TimerEvent&)
{
  static uint32_t counter = 0;

  static tf::TransformBroadcaster br;

  tf::Transform t;

  ros::Time time = ros::Time::now();

  t.setOrigin(tf::Vector3(0.0, 0.0, sin(float(counter)/140.0) * 2.0));
  t.setRotation(tf::Quaternion(0.0, 0.0, 0.0, 1.0));
  br.sendTransform(tf::StampedTransform(t, time, "base_link", "moving_frame"));

  t.setOrigin(tf::Vector3(0.0, 0.0, 0.0));
  t.setRotation(tf::createQuaternionFromRPY(0.0, float(counter)/140.0, 0.0));
  br.sendTransform(tf::StampedTransform(t, time, "base_link", "rotating_frame"));

  counter++;
}
```



Finally, `processFeedback()` is used to print output to rosconsole
when feedback arrives:

Source:
[basic_controls.cpp](https://github.com/ros-visualization/visualization_tutorials/blob/groovy-devel/interactive_marker_tutorials/src/basic_controls.cpp)



```cpp
void processFeedback( const visualization_msgs::InteractiveMarkerFeedbackConstPtr &feedback )
{
  std::ostringstream s;
  s << "Feedback from marker '" << feedback->marker_name << "' "
      << " / control '" << feedback->control_name << "'";

  std::ostringstream mouse_point_ss;
  if( feedback->mouse_point_valid )
  {
    mouse_point_ss << " at " << feedback->mouse_point.x
                   << ", " << feedback->mouse_point.y
                   << ", " << feedback->mouse_point.z
                   << " in frame " << feedback->header.frame_id;
  }

  switch ( feedback->event_type )
  {
    case visualization_msgs::InteractiveMarkerFeedback::BUTTON_CLICK:
      ROS_INFO_STREAM( s.str() << ": button click" << mouse_point_ss.str() << "." );
      break;

    case visualization_msgs::InteractiveMarkerFeedback::MENU_SELECT:
      ROS_INFO_STREAM( s.str() << ": menu item " << feedback->menu_entry_id << " clicked" << mouse_point_ss.str() << "." );
      break;

    case visualization_msgs::InteractiveMarkerFeedback::POSE_UPDATE:
      ROS_INFO_STREAM( s.str() << ": pose changed"
          << "\nposition = "
          << feedback->pose.position.x
          << ", " << feedback->pose.position.y
          << ", " << feedback->pose.position.z
          << "\norientation = "
          << feedback->pose.orientation.w
          << ", " << feedback->pose.orientation.x
          << ", " << feedback->pose.orientation.y
          << ", " << feedback->pose.orientation.z
          << "\nframe: " << feedback->header.frame_id
          << " time: " << feedback->header.stamp.sec << "sec, "
          << feedback->header.stamp.nsec << " nsec" );
      break;

    case visualization_msgs::InteractiveMarkerFeedback::MOUSE_DOWN:
      ROS_INFO_STREAM( s.str() << ": mouse down" << mouse_point_ss.str() << "." );
      break;

    case visualization_msgs::InteractiveMarkerFeedback::MOUSE_UP:
      ROS_INFO_STREAM( s.str() << ": mouse up" << mouse_point_ss.str() << "." );
      break;
  }

  server->applyChanges();
}
```
