# Markers

The **Markers** display allows programs to add primitive shapes to the 3D view by publishing [visualization_msgs/Marker](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html) or [visualization_msgs/MarkerArray](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/MarkerArray.html) messages. See the [Markers: Sending Basic Shapes tutorial](../tutorial_basic_shapes.md).

![Markers display](../doc/Markers.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Topic | Topic to subscribe to. The display also subscribes to `<topic>_array` as a MarkerArray topic. | Any valid graph resource name | `visualization_marker` |

## Example

First, advertise on the `visualization_marker` topic:

```cpp
ros::Publisher vis_pub = node_handle.advertise<visualization_msgs::Marker>(
    "visualization_marker", 0);
```

Then fill a Marker message and publish it:

```cpp
visualization_msgs::Marker marker;
marker.header.frame_id = "base_link";
marker.header.stamp = ros::Time();
marker.ns = "my_namespace";
marker.id = 0;
marker.type = visualization_msgs::Marker::SPHERE;
marker.action = visualization_msgs::Marker::ADD;
marker.pose.position.x = 1;
marker.pose.position.y = 1;
marker.pose.position.z = 1;
marker.pose.orientation.x = 0.0;
marker.pose.orientation.y = 0.0;
marker.pose.orientation.z = 0.0;
marker.pose.orientation.w = 1.0;
marker.scale.x = 1;
marker.scale.y = 0.1;
marker.scale.z = 0.1;
marker.color.a = 1.0;
marker.color.r = 0.0;
marker.color.g = 1.0;
marker.color.b = 0.0;
// Only needed when using a MESH_RESOURCE marker:
marker.mesh_resource = "package://pr2_description/meshes/base_v0/base.dae";
vis_pub.publish(marker);
```

You can also publish many markers at once with a `visualization_msgs/MarkerArray` message on the `visualization_marker_array` topic.

The timestamp above is `ros::Time()`, or time zero. RViz treats it specially and displays the marker regardless of the current time. With any other timestamp, RViz displays the marker only if the timestamp is close enough to the current time, as determined by TF.

**Don't forget to set `color.a = 1` or your marker will be invisible!**

## Marker message fields

- `ns`: Namespace for the markers. Together with `id`, it forms a unique identifier.
- `id`: Unique ID assigned to the marker. IDs must be unique within the namespace.
- `type`: Marker type, such as Arrow or Sphere; see the [Marker message definition](https://docs.ros.org/en/rolling/p/visualization_msgs/msg/Marker.html).
- `action`: `0` adds or modifies; `1` is deprecated; `2` deletes; since Indigo, `3` deletes all markers.
- `pose`: Position and orientation (x/y/z position and x/y/z/w quaternion).
- `scale`: Scale applied before position and orientation. `[1, 1, 1]` means a 1 m cube.
- `color`: RGBA color with values from 0 to 1. Alpha defaults to 0, so set it or the marker is invisible.
- `points`: Used by Points, line strips, line lists, and cube/sphere lists. It can also specify an arrow's start and end points.
- `colors` (1.1+): Per-vertex colors for marker types using `points` (alpha is not supported).
- `lifetime`: Automatically deletes the marker after the duration. Receiving the same namespace/ID again resets the countdown.
- `frame_locked` (1.1+): Retransforms the marker into the current location of its frame on each update cycle.
- `text` (1.1+): Text for the `TEXT_VIEW_FACING` marker type.
- `mesh_resource` (1.1+): URI of the mesh for `MESH_RESOURCE`, using `resource_retriever` URI syntax, including `package://`.

## Marker types

### Arrow (`ARROW=0`)

![Arrow marker](../doc/ArrowMarker.png)

An arrow can be specified by pose/orientation or by start/end points:

- With position and orientation, the pivot is at the tip of the tail; the identity orientation points along +X. `scale.x` is arrow length, `scale.y` width, and `scale.z` height.
- If `points` is populated, point 0 is the start and point 1 the end. `scale.x` is shaft diameter and `scale.y` head diameter. A nonzero `scale.z` specifies head length.

### Cube (`CUBE=1`)

![Cube marker](../doc/CubeMarker.png)

The pivot is at the center of the cube.

### Sphere (`SPHERE=2`)

![Sphere marker](../doc/SphereMarker.png)

The pivot is at the center of the sphere. `scale.x`, `scale.y`, and `scale.z` set its diameters along each axis; different values produce an ellipsoid.

### Cylinder (`CYLINDER=3`)

![Cylinder marker](../doc/CylinderMarker.png)

The pivot is at the center of the cylinder. `scale.x` and `scale.y` set its diameters (different values produce an ellipse), and `scale.z` sets its height.

### Line Strip (`LINE_STRIP=4`)

![Line strip marker](../doc/LineStripMarker.png)

Draws a line between each pair of consecutive points: 0-1, 1-2, 2-3, and so on. Only `scale.x` is used, controlling line width. The marker pose is still applied to the points relative to the header frame. Since visualization 1.1, the `colors` field can optionally specify per-vertex colors.

### Line List (`LINE_LIST=5`)

![Line list marker](../doc/LineListMarker.png)

Draws a line between each pair of points: 0-1, 2-3, 4-5, and so on. Only `scale.x` is used, controlling line width. The marker pose is still applied to the points relative to the header frame. Since visualization 1.1, per-vertex colors can be specified; each line segment interpolates color from its start to end point.

### Cube List (`CUBE_LIST=6`)

![Cube list marker](../doc/CubeListMarker.png)

A cube list has the same properties for every cube except position. It uses `points` for cube positions and all cubes must have the same scale. Using a list allows RViz to batch rendering and is much faster than individual markers or a MarkerArray. Since visualization 1.1, `colors` can specify per-cube colors.

### Sphere List (`SPHERE_LIST=7`)

![Sphere list marker](../doc/SphereListMarker.png)

A sphere list has the same properties for every sphere except position. It uses `points` for sphere positions and all spheres must have the same scale. Using a list allows RViz to batch rendering and is much faster than individual markers or a MarkerArray. Since visualization 1.1, `colors` can specify per-sphere colors. The marker pose is still applied to the points.

### Points (`POINTS=8`)

![Points marker](../doc/PointsMarker.png)

Uses the `points` field. `scale.x` sets point width and `scale.y` sets point height. The marker pose is still applied to the points. Since visualization 1.1, `colors` can specify per-point colors.

### View-Oriented Text (`TEXT_VIEW_FACING=9`, 1.1+)

![View-oriented text marker](../doc/text_view_facing_marker.png)

Displays text at a 3D position, always oriented to face the view. It uses the `text` field; only `scale.z` is used, setting the height of an uppercase "A".

### Mesh Resource (`MESH_RESOURCE=10`, 1.1+)

![Mesh resource marker](../doc/mesh_resource_marker.png)

Uses the `mesh_resource` field. Supported mesh types include binary STL and Ogre `.mesh` (visualization 1.0), with COLLADA `.dae` added in 1.1. The URI uses `resource_retriever` syntax, including `package://`.

Mesh scale is relative: `(1, 1, 1)` displays the size specified in the mesh file, while `(1, 1, 2)` doubles its height without changing width or depth. If `mesh_use_embedded_materials` is true and the mesh supports embedded materials (such as COLLADA), those materials are used instead of the marker color. Since version 1.8, a nonzero marker color (any of r, g, b, or a differs from zero) tints the embedded material.

### Triangle List (`TRIANGLE_LIST=11`, 1.1+)

![Triangle list marker](../doc/triangle_list_marker.png)

Uses `points` and optionally `colors`. Every group of three points forms a triangle: 0-1-2, 3-4-5, and so on. The marker pose and scale are still applied to the points relative to the header frame.

## Rendering complexity

A single marker is less expensive to render than many markers. For example, a single cube list can render thousands of cubes more efficiently than thousands of individual cube markers.
