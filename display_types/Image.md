# Image

The **Image** display creates a new rendering window with an [sensor_msgs/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html). Unlike the Camera display, it does not use a CameraInfo message. This display was introduced in Diamondback.

| Property | Description | Valid values | Default |
| --- | --- | --- | --- |
| Alpha | The amount of transparency to apply to the image. | 0-1 | 1 |
| Image Topic | The image topic to subscribe to. | Any valid graph resource name | Empty string |

## Supported image encodings

RViz supports RGB8, RGBA8, BGR8, BGRA8, MONO8, MONO16, Bayer encoded (treated as MONO8), 8UC4 and 8SC4 (treated as BGRA8), 8UC3 and 8SC3 (treated as BGR8), 8UC1 and 8SC1 (treated as MONO8), and 16UC1 and 16SC1 (treated as MONO16).
