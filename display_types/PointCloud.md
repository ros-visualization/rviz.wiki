# Point Cloud and Point Cloud2

The **Point Cloud** display shows data from the legacy [`sensor_msgs/PointCloud`](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/PointCloud.html) message. **Point Cloud2** displays the recommended [`sensor_msgs/PointCloud2`](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/PointCloud2.html) message. PointCloud2 is compatible with the [Point Cloud Library](https://index.ros.org/p/pcl/)'s native [`pcl::PointCloud<T>`](https://www.ros.org/doc/api/pcl/html/classpcl_1_1PointCloud.html) type when published using [pcl_ros](https://index.ros.org/p/pcl_ros/).

![Point Cloud display](../doc/PointCloud.png)

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Selectable | Whether the cloud can be selected using the selection tool. | True, False | True |
| Style | Rendering style, ordered by computational expense. | Points, Billboards, Billboard Spheres, Boxes | Billboards |
| Channel | Channel used to color points. Options depend on the most recent cloud. | Intensity, Color (RGB), Normal Sphere, Curvature | First available channel |
| Alpha | Transparency of points. Values other than 1 may cause rendering artifacts. | 0-1 | 1 |
| Min Color | Color assigned to the minimum intensity. | RGB values from 0 to 255 | (0, 0, 0) |
| Max Color | Color assigned to the maximum intensity. | RGB values from 0 to 255 | (255, 255, 255) |
| Billboard Size | Size, in meters, of billboards or boxes. Does not affect Points style. | 0.0001+ | 0.01 |
| Autocompute Intensity Bounds | Whether to compute the minimum and maximum intensity automatically. | True, False | True |
| Min Intensity | Minimum value for intensity channel coloring. | Less than Max Intensity | 0 |
| Max Intensity | Maximum value for intensity channel coloring. | Greater than Min Intensity | 4096 |
| Decay Time | Time to retain data before removing it. Zero displays only the latest cloud. | 0+ | 0 |
| Topic | Topic to subscribe to. | Any valid graph resource name | Empty string |

## Rendering styles

### Points

Points have a fixed on-screen size, currently 3 by 3 pixels. This can make more detail visible from far away, while point density appears to decrease as you get closer.

![Points rendering style](../doc/Points.png)

### Billboards

Billboards are camera-facing quads with real-world size.

![Billboards rendering style](../doc/Billboards.png)

### Billboard Spheres

Billboard Spheres look like spheres and provide contrast to help distinguish individual points when they overlap.

![Billboard Spheres rendering style](../doc/BillboardSpheres.png)

### Boxes

Boxes are cubes in the world.

![Boxes rendering style](../doc/Boxes.png)

## Channels

Point clouds can have any number of channels. For a Laser Scan display, the only available channel is `Intensity`. This section describes how each channel affects point color or position.

### Intensity

Valid channel names are `intensity` and `intensities`. Intensity affects only point color. The intensity channel uses the minimum and maximum intensity and color values to compute each point's color:

```text
norm_i = (i - min_i) / (max_i - min_i)
final_c = (norm_i * max_c) + ((1 - norm_i) * min_c)
```

Here, `min_i` and `max_i` are the configured intensity bounds, `min_c` and `max_c` are the configured endpoint colors, and `i` is the point's intensity.

### RGB

Valid channel names are `rgb` (one channel) or `r`, `g`, and `b` (three channels). RGB affects only point color. The three-channel form uses floating-point values from 0 to 1. In the single-channel form, the channel's float is reinterpreted as three bytes with values from 0 to 255; `0xff0000` is red, `0xff00` is green, and `0xff` is blue.

```cpp
int rgb = 0xff0000;
float float_rgb = *reinterpret_cast<float*>(&rgb);
```

```python
float_rgb = struct.unpack('f', struct.pack('i', 0xff0000))[0]
```

### Normal Sphere

Valid channel names are `nx`, `ny`, and `nz` (all three are required). Normal Sphere affects only point position: these channels position points instead of the values in the points array.

### Curvature

Valid channel names are `curvature` and `curvatures`. Curvature is colored in the same way as the Intensity channel.
