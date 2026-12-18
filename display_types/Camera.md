# Camera

The **Camera** display creates a new rendering window from the perspective of a camera and overlays the camera image. The subscribed [sensor_msgs/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html) topic must be part of a camera and have a corresponding [sensor_msgs/CameraInfo](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/CameraInfo.html) topic named `camera_info`. For example:

![Camera display](../doc/Camera.png)

```text
/wide_stereo/left/image_rect
/wide_stereo/left/camera_info
```

The Camera display assumes a Z-forward, X-right frame, rather than the normal X-forward, Y-left robot frame.

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Alpha | The amount of transparency to apply to the image overlay. | 0-1 | 1 |
| Image Topic | The image topic to subscribe to. The display automatically generates the corresponding CameraInfo topic based on it. | Any valid graph resource name | Empty string |

## Supported image encodings

RViz supports RGB8, RGBA8, BGR8, BGRA8, MONO8, MONO16, Bayer encoded (treated as MONO8), 8UC4 and 8SC4 (treated as BGRA8), 8UC3 and 8SC3 (treated as BGR8), 8UC1 and 8SC1 (treated as MONO8), and 16UC1 and 16SC1 (treated as MONO16).
