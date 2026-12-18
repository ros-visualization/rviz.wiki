# Grid

The **Grid** display shows a grid of lines centered at the origin of the target frame.

![Grid display](../doc/Grid.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Plane Cell Count | Number of cells to draw in the plane of the grid. | 1+ | 10 |
| Normal Cell Count | Number of cells to draw along the normal of the grid. A nonzero value makes the grid 3D. | 0+ | 0 |
| Cell Size | Length, in meters, of the side of each cell. | 0.0001+ | 1 |
| Line Style | Rendering operation for drawing the lines. Lines stay the same width regardless of distance; billboards have real-world width. | Lines, Billboards | Lines |
| Line Width | Width of lines in meters. Applies only to Billboard style. | 0.0001+ | 0.03 |
| Color | Color of the lines. | RGB values from 0 to 255 | (127, 127, 127) |
| Alpha | Transparency of the lines. | 0-1 | 0.5 |
| Plane | Plane along which to draw the grid. | XY, XZ, YZ | XY |
