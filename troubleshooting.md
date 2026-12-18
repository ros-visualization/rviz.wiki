# Troubleshooting

## Contents

- [Turning off hardware acceleration](#turning-off-hardware-acceleration)
- [Problems you may encounter](#problems-you-may-encounter)
  - [Help! My data is not showing up!](#help-my-data-is-not-showing-up)
  - [OpenGL-related crashes](#opengl-related-crashes)
    - ["Cannot create GL vertex buffer"](#cannot-create-gl-vertex-buffer)
    - [No OpenGL Support](#no-opengl-support)
    - ["No GLX FBConfig support" under VirtualBox](#no-glx-fbconfig-support-under-virtualbox)
    - [Segfault during startup](#segfault-during-startup)
  - [Other crashes](#other-crashes)
    - ["Zero sized texture surface"](#zero-sized-texture-surface)
    - [Segfault in i915\_dri.so](#segfault-in-i915_dri-so)
    - [Bad Drawable](#bad-drawable)
  - [Multiple Monitors](#multiple-monitors)
- [How to make a usable bug report](#how-to-make-a-usable-bug-report)

## Turning off hardware acceleration

If your system uses the Mesa graphics drivers (e.g. for Intel GPUs, inside a VM), hardware acceleration can cause problems. To get around this, disable it before running RViz:

```bash
export LIBGL_ALWAYS_SOFTWARE=1
rosrun rviz rviz
```

## Problems you may encounter

### Help! My data is not showing up!

RViz uses [tf](https://wiki.ros.org/tf) to transform data based on the `frame_id` and `stamp` members in the message header ([roslib/Header](http://docs.ros.org/en/api/roslib/html/msg/Header.html)). [tf](https://wiki.ros.org/tf) issues are the most common reason for data to fail to be displayed.

There are generally three reasons for failure along these lines:

1. You don't have a [tf](https://wiki.ros.org/tf) transform tree set up. Possible solutions in this case:

   - Set both the [Fixed and Target Frames](user_guide.md#Frames) to the same value as what is specified in the `frame_id` for the topic that is not receiving data.
   - Find a node that is supposed to be running but actually is not. Usually [robot_state_publisher](https://wiki.ros.org/robot_state_publisher) is supposed to publish tf:

     ```bash
     rostopic echo /tf
     rostopic info /tf
     ```

     Check that it subscribes to `/joint_states`:

     ```bash
     rosnode info robot_state_publisher
     ```

     Find the node that's supposed to publish the topic:

     ```bash
     rostopic echo /joint_states
     rostopic info /joint_states
     ```

   - Check if `rosparam get use_sim_time` returns `true`, but there is no `/clock` topic being published. This means you're expecting to run the robot in simulation, but [Gazebo](https://wiki.ros.org/gazebo), which publishes the topic, might not be running. In this case, run `rosparam set use_sim_time false`.

2. You have a transform tree. Make sure the [Fixed Frame](user_guide.md#FixedFrame) is set to a frame that exists in your system. You can use the [TF display](https://wiki.ros.org/rviz/DisplayTypes/TF) to help see if you have your frames set right.

3. You have a transform tree, and the [Fixed Frame](user_guide.md#FixedFrame) exists in it. This is often a timing or frame problem. See the [tf troubleshooting page](https://wiki.ros.org/tf/Troubleshooting) for more information.

Another common reason for nothing showing up is if the data being displayed is not visible from your current view. Try moving around, zooming in/out, or possibly switching to the top-down orthographic view to find out where things are.

### OpenGL-related crashes

#### "Cannot create GL vertex buffer"

```text
[ERROR] [1315474799.086848538]: Caught exception while loading: OGRE EXCEPTION(7:InternalErrorException): Cannot create GL vertex buffer in GLHardwareVertexBuffer::GLHardwareVertexBuffer at /tmp/buildd/ros-electric-visualization-common-1.6.0/debian/ros-electric-visualization-common/opt/ros/electric/stacks/visualization_common/ogre/build/ogre_src_v1-7-1/RenderSystems/GL/src/OgreGLHardwareVertexBuffer.cpp (line 46)
```

This is caused by a lack of the `GL_ARB_vertex_buffer_object` OpenGL extension. I have seen two causes for this apparent lack:

- Running RViz remotely (which is not supported).
- A version mismatch between `libGL.so` and the OpenGL driver.

More details and a fix for the mismatch are at [ROS Answers - rviz-in-ros-electric](http://answers.ros.org/question/2109/rviz-in-ros-electric?answer=3627#3627).

#### No OpenGL Support

```text
OgreGLSupport.cpp:57: virtual void Ogre::GLSupport::initialiseExtensions(): Assertion `pcVer && "Problems getting GL version string using glGetString"' failed.
```

This means you don't have OpenGL support available. Running through a virtualization environment that does not support hardware-accelerated 3D is a common cause of this, as is not having the correct drivers installed under Linux.

In general, if there are proprietary graphics drivers for your hardware in Linux, use them instead of the (non-accelerated) open source ones.

#### "No GLX FBConfig support" under VirtualBox

```text
OGRE EXCEPTION(3:RenderingAPIException): No GLX FBConfig support on
your display in GLXGLSupport::GLXGLSupport at OgreGLXGLSupport.cpp
```

Unfortunately, hardware-accelerated 3D in VirtualBox is still experimental, and this is a known issue with Ogre + VirtualBox:

- [Ogre3D forum discussion](http://www.ogre3d.org/forums/viewtopic.php?f=2&t=49278&p=350053)

#### Segfault during startup

Various OpenGL or Ogre things can go wrong during startup. One of them seems to relate to the render-to-texture system. Ogre supports 3 different modes, and RViz uses the "PBuffer" mode by default. Some users have reported some modes cause a segfault during startup, but it is not clear which should be used when.

If you have a problem and want to try another "RTT mode", run RViz with the environment variable `OGRE_RTT_MODE` set to either `Copy`, `PBuffer`, or `FBO`. For example:

```bash
export OGRE_RTT_MODE=Copy
```

For the discussion and to give feedback about what works and what doesn't, please see [this bug report](https://code.ros.org/trac/ros-pkg/ticket/4830#comment:16).

### Other crashes

#### "Zero sized texture surface"

```text
terminate called after throwing an instance of 'Ogre::RenderingAPIException'
  what():  OGRE EXCEPTION(3:RenderingAPIException): Zero sized texture surface on texture NavViewMapTexture0 face 0 mipmap 0. Probably, the GL driver refused to create the texture. in GLTexture::_createSurfaceList at OgreGLTexture.cpp (line 394)
```

This is caused by using a [Map display](https://wiki.ros.org/rviz/DisplayTypes/Map) on a graphics card that does not support textures larger than 2048 pixels on a side. **Fixed in version 0.3**

#### Segfault in i915\_dri.so

This is a bug in the Intel graphics driver on certain Linux systems -- Ubuntu Intrepid and Jaunty are known to have this issue. There is currently no known fix/workaround except upgrading to Ubuntu Karmic or downgrading to Ubuntu Hardy.

The callstack for this crash looks similar to:

```text
#0  0x00007febd7378a8b in ?? () from /usr/lib/dri/i915_dri.so
#1  0x00007febd7390d8a in ?? () from /usr/lib/dri/i915_dri.so
#2  0x00007febd73868ef in _tnl_run_pipeline () from /usr/lib/dri/i915_dri.so
#3  0x00007febd72df7c4 in ?? () from /usr/lib/dri/i915_dri.so
#4  0x00007febd7386eb0 in _tnl_draw_prims () from /usr/lib/dri/i915_dri.so
#5  0x00007febd737f88e in ?? () from /usr/lib/dri/i915_dri.so
#6  0x00007febd72ac5d1 in intel_clear_tris () from /usr/lib/dri/i915_dri.so
#7  0x00007febd72aca67 in ?? () from /usr/lib/dri/i915_dri.so
#8  0x00007febd773394d in Ogre::GLRenderSystem::clearFrameBuffer (
    this=0x7febd7a24d28, buffers=<value optimized out>,
    colour=<value optimized out>, depth=1, stencil=0)
    at OgreGLRenderSystem.cpp:3119
#9  0x00007febebcee5f7 in Ogre::SceneManager::_renderScene (
    this=0x7febd7a629c8, camera=0x7febd7a29638, vp=0x7febd7a28cc8,
    includeOverlays=<value optimized out>) at OgreSceneManager.cpp:1345
#10 0x00007febebcc274c in Ogre::RenderTarget::updateImpl (this=0x7febd7a268a8)
    at OgreRenderTarget.cpp:113
#11 0x00007febebcc22dc in Ogre::RenderTarget::update (this=0x1f24288, swap=160)
    at OgreRenderTarget.cpp:501
#12 0x00007febebcae42f in Ogre::RenderSystem::_updateAllRenderTargets (
    this=<value optimized out>, swapBuffers=false) at OgreRenderSystem.cpp:112
#13 0x00007febebce0e55 in Ogre::Root::_updateAllRenderTargets (
    this=0x7febd7a21908) at OgreRoot.cpp:1136
...
```

The output on the command line may include:

```text
get fences failed: -1
param: 6, val: 0
```

#### Bad Drawable

From [this TurtleBot simulation handout](http://www.cse.sc.edu/~jokane/teaching/574/notes-turtlebot-sim.pdf):

Depending on the specific hardware on which you run RViz, you may sometimes see errors when you attempt to start RViz. This could be either a dreaded "Segmentation Fault", or an error about something called a "Bad Drawable". In both cases, the error is fatal but intermittent. This is a symptom of a known bug when RViz is used with certain video cards (see the section above). There are two workarounds you can try:

- First, you can try setting the environment variable `OGRE_RTT_MODE` to one of these three strings: `Copy`, `PBuffer`, or `FBO`. This setting changes some of the internal details of how the window is rendered. Depending on your configuration, you may have better success with one of these options than others.
- Second, since the problem is intermittent, you can simply try starting RViz again and again until it succeeds. The best way to do this is to use a launch file, and include `respawn="true"` in the node tag for RViz.

[For more detail, see this ticket](https://code.ros.org/trac/ros-pkg/ticket/4830).

### Multiple Monitors

Some graphics drivers don't like when a 3D accelerated application spans multiple monitors. Some drivers even only accelerate the primary display. In either of these cases RViz may become slow or unresponsive.

In the first case, simply prevent the 3D window from spanning multiple monitors. In the second, open RViz on your primary display.

## How to make a usable bug report

If you haven't found a solution on this page, on [ROS Answers](http://answers.ros.org), or a Google search (the [Ogre3D](http://www.ogre3d.org) package has a great [discussion forum](http://www.ogre3d.org/forums/) for instance), please follow these instructions when reporting a bug.

We need a lot of data about a crash or other failure in order to understand the cause. Please include as much of this data as you can:

- **`rosrun rviz system_info.sh`:** This command prints basic information about your OS and graphics card. Include the output.
- **`Ogre.log`:** Run RViz with the `-l` option (`rosrun rviz rviz -l`) to produce an `Ogre.log` file in the current directory. Include the file.
- **RViz output:** RViz prints useful information at startup, like the Ogre version number and the RTT mode, as well as potentially relevant warning and error messages. Include the RViz console output. If you have to leave some out to make it a reasonable size, include at least the start and end portions.
- **Stack trace:** Run RViz in gdb, wait for the crash to happen, then type `backtrace`. Include the full results.
- **Core file:** A core file is a dump of all the memory in use by a program when it crashed, so gives even more information than a stack trace. To get a core file (in Linux, specifically in the Bash shell):
  1. Run `ulimit -c unlimited` to remove the core file size limit (the default is size 0).
  2. Run RViz and cause the crash.
  3. A file named `core` or similar (sometimes with a process ID number in the name) should appear in the current directory. Include the core file.

Include as much of this information as you can and report the bug on [RViz GitHub Issues](https://github.com/ros-visualization/rviz/issues), or ask a question on [ROS Answers](http://answers.ros.org).

Please search the existing tickets and questions before posting to make sure yours is not a duplicate.

Thanks!
