On ubuntu, after an installation through pip, the following error may happen:

`qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.`
`This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.`

`Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, wayland-egl, wayland, wayland-xcomposite-egl, wayland-xcomposite-glx, webgl, xcb.`

`Aborted (core dumped)`

In such case set the environnement variable `QT_DEBUG_PLUGINS` to `1` and relaunch the application. This time, you should get more information about the error (usually a missing pakcage/library such as libxcb-xinerama0)