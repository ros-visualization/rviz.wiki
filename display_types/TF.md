# TF

The **TF** display shows the [tf](https://wiki.ros.org/tf) transform tree. It can show frame names, frame axes, and arrows from each frame to its parent. When axes are shown, X is red, Y is green, and Z is blue.

![TF display](../doc/TF.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Show Names | Display frame names. | True, False | True |
| Show Axes | Display frame axes. | True, False | True |
| Show Arrows | Display arrows from child to parent. | True, False | True |
| All Enabled | Whether all frames should be shown. | True, False | True |

## Per-frame properties

| Property | Description | Default |
| --- | --- | --- |
| Enabled | Whether to show this frame. | Value of All Enabled |
| Parent | Name of this frame's parent. | |
| Position | Position of the frame in the fixed frame's reference. | |
| Orientation | Orientation of the frame in the fixed frame's reference. | |
