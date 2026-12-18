# Robot Model

The **Robot Model** display shows a robot's links, defined by a [URDF](https://wiki.ros.org/urdf), in poses determined by the [tf](https://wiki.ros.org/tf) transform tree.

![Robot Model display](../doc/RobotModel.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Visual Enabled | Draw the robot's visual representation. | True, False | True |
| Collision Enabled | Draw the robot's collision representation. | True, False | False |
| Update Rate | Rate, in seconds, for updating each link pose. Small values affect performance. | 0.01+ | 0.1 |
| Alpha | Transparency of the links. | 0-1 | 1 |
| Robot Description | Parameter from which to retrieve the URDF. Uses `searchParam()` to search the parameter tree. | Any valid graph resource name | `robot_description` |
| TF Prefix | (New in C Turtle.) TF prefix prepended to link names loaded from the URDF. | Any valid TF prefix | Empty |

## Per-link properties

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Show Trail | Draw a trail behind the link, originating at its origin. | True, False | False |
| Show Axes | Draw axes at the origin of the link. | True, False | False |

The Robot Description parameter must contain embedded XML, not a path to a file. A launch file can load it from a file:

```xml
<param name="robot_description" textfile="$(find packagename)/model.xml" />
```

The URDF must define a `<visual>` or `<collision>` element for the robot to be visible. See the [URDF Link XML format](https://wiki.ros.org/urdf/XML/link).
