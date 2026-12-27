# ![](/icons/play.webp) Getting Started {#getting-started}

## Welcome to Nomad! {#welcome-to-nomad}

Nomad is a 3d sculpting app that works on many devices, and works best on tablets with a pressure sensitive stylus, eg an Apple iPad and pencil, or a Samsung Galaxy Tab with stylus.

It is inspired by desktop sculpting apps like Zbrush and Blender, with a focus on an easy to understand UI, without sacrificing on features. If you've used 3d sculpting apps before, Nomad will feel very familiar.

If this is your first time doing 3d sculpting, then it's good to know some basics.

::: tip Prefer video?
Youtube now has a LOT of beginner video tutorials, here are some great links:

* [Nomad Sculpt Crash Course by Dave Reed](https://www.youtube.com/watch?v=69m86ICy2Q4)
* [Nomad Sculpt Beginner tutorial by Small Robot Studio](https://www.youtube.com/watch?v=J644wXoTiww)
* [NOMAD FOR BEGINNERS series by SouthernGFX](https://www.youtube.com/watch?v=bEh0WxRoOmg)
* [Nomad Sculpt 3D Lettering Course by Nebenzu](https://www.youtube.com/playlist?list=PLCfNFqVeOd4H1nZ3siMScEb7OdJS5lycY)
* [Nomad Sculpt Techniques Course by Nebenzu](https://www.youtube.com/playlist?list=PLCfNFqVeOd4G8qlp5kvTAOKnPADt5OVnA)

It's worth checking the main channel for those creators, they frequently post new tutorials.
:::

## Your first sculpt {#your-first-sculpt}

When you first start Nomad you'll see a sphere on screen. Simply drag your stylus on the sphere to start sculpting. Symmetry is enabled by default to make sculpting easier.

![](/videos/gettingstarted_01.mp4)

To make the brush bigger or smaller, use the radius slider on the left.

![](/videos/gettingstarted_02.mp4)

To make the brush stronger or weaker, use the intensity slider on the left.

![](/videos/gettingstarted_03.mp4)

The default tool is the `Clay` tool, and it adds to the surface. To subtract from the surface, tap the `Sub` button on the left. To add to the surface, tap the Sub button again.

![](/videos/gettingstarted_04.mp4)

To smooth the surface, tap the `Smooth` button. To go back to regular sculpting, tap the Smooth button again.

![](/videos/gettingstarted_05.mp4)

To rotate around the model, drag in empty space outside the model.

![](/videos/gettingstarted_06.mp4)

To zoom, use the two finger zoom/pinch gesture.

![](/videos/gettingstarted_07.mp4)

To pan the camera, press 2 fingers on the screen and drag.

![](/videos/gettingstarted_08.mp4)

If you make a mistake, a 2 finger tap will undo, or use the undo button in the lower left. 

![](/videos/gettingstarted_09.mp4)

::: tip Desktop release
On desktop, the alt/opt key is used to control the camera:

* tip drag in empty space = rotate camera
* alt+tip drag = pan
* alt+tip drag, then let go of alt = zoom (same as zbrush)

With Wacom tablets that have 2 or more buttons on the pen, use the Wacom settings to configure the tip and buttons like this:

* tip = left click
* lower rocker = middle click
* upper rocker = right click

With those settings, you can manipulate the camera purely with the pen:

* upper rocker and hover move = rotate camera
* lower rocker and hover move = pan
:::

## Add color {#add-color}

Nomad allows you to paint the surface of your sculpt. From the tool menu on the right, find the `Paint` tool, and click it. At the bottom of the left toolbar, a preview of the current color and material appears. Tap it to open the paint menu, scroll down to the color selector, choose a color, and paint on your model.

![](/videos/gettingstarted_10.mp4)

To erase, tap the `Erase` button on the left toolbar, then erase on the surface. Tap the erase button again to get back into paint mode.

![](/videos/gettingstarted_11.mp4)

Using the clay brush in add/sub modes, smooth, paint, see if you can make a simple cartoon head:

![](/images/gettingstarted_head1.webp)

## Other tools {#other-tools}

The tool pallette has many tools to help with sculpting. So far you've used the clay brush (the default starting tool), smooth, and paint. Because smooth is used frequently, it has an extra shortcut in the left hand toolbar.

The tools in Nomad can do a wide variety of things, from sculpting related tools like move, crease, inflate, to tools like split and trim that are more like carpentry or metalwork tools. The [Tools](tools.md) page has more info.

See if you can use the move, crease, inflate, and smooth tools to add more detail to your head, change its shape:

![](/images/gettingstarted_head2.webp)

Now that you know the basics of Nomad, lets look at the rest of the interface.

## Interface {#interface}

![](/images/interface_overview1.webp)

* `Top menus` - The menus to access most of Nomads features. The top-left menus mainly cover scene and object features, the top-right menus are related to tools. On smaller screens these menus will collapse together to save space.
* `Stats` - Information about the scene, the current object, mask status, memory usage.
* `Navigator` - A helper to show what side of the sculpt you're looking at, as well as a shortcut to jump to different views. Tapping a side will jump the view to it. Dragging the navigator will rotate. Tap the small icons next to it to frame the current object, reset to the default home view, lock the camera, or toggle the grid. Its look (a cube, a sphere or a gnomon) and placement can be changed in the [Settings](settings.md#snap-cube).
* `Toolbox` - Nomad's tools are available from this scrollable region.
* `Left toolbar` - Sliders for radius and intensity for most tools, context specific buttons for other tools, and shortcuts for symmetry, the tool alt/sub mode, smoothing, masking, hiding, face groups, the gizmo, and paint options. You can reorder the shortcuts in the [Interface](interface.md#side-bar) menu.
* `Bottom toolbar` - Shortcuts for commonly used features, explained below.

::: tip Left handed?
You can mirror the placement and ordering of all the toolbars, see [Mirror top bar](interface.md#mirror-top-bar) and other related options.
:::

## Bottom toolbar {#bottom-toolbar}

![](/images/interface_bottom_toolbar.webp)

* `Undo` - revert the last operation
* `Redo` - restore the last undo operation
* `History` - acccess history options, explained in the [History](history.md) menu.
* `Solo` - Toggle showing only the current object, or all objects
* `X-Ray` - Make all other objects render in x-ray mode, and the current object solid. A long press or swipe up will allow you to pick the x-ray matcap and color, and which objects it applies to.
* `Voxel` - A shortcut for the [Voxel Remesher](topology.md#voxel-remesher) voxel remesh button. A long press or swipe up will reveal the voxel remesh options, such as the resolution.
* `Grid` - Toggle displaying the grid. A long press or swipe up will reveal options for the grid, such as its color and snapping.
* `Wireframe` - Toggle a wireframe overlay. A long press or swipe up will reveal options for the wireframe.
* `Inspector` - Toggle viewing extra data about the current mesh. By default it will display UVs, but a long press or swipe up will allow you to inspect other properties if they exist, and if this is displayed in the background or on the mesh.
* `Logs` - Show or hide a window with Nomad's debugging logs.
* `Face Group` - Toggle the face group overlay, see the [Face Group](tools.md#facegroup) tool.

You can add, remove and reorder these shortcuts in the [Interface](interface.md#add-shortcuts-bottom) menu.

## Next steps {#next-steps}

What you should learn next is up to you, and what you find interesting! Here's some suggestions:

Want to learn more about the sculpting tools? Head to the [Tools](tools.md) section.

Want to export your models? Or import models to sculpt on? Or create images of your sculpts? Head to the [Files](files.md) section.

Do you want to learn more about controlling detail on your sculpt? Head to the [Topology](topology.md) section and learn about multires and decimation.

Do you want to work with more objects? Combine simple objects and primitives into a bigger scene? Head to the [Scene](scene.md) section.

Do you want to want to learn *everything* about Nomad? Good choice! This manual covers all of Nomad, includes lots of tips and tricks, and has a great search function at the top. Use the navigation on the left to learn more.

If you prefer video, Holger Schönischka has made a huge collection of tips and tricks for Nomad on Youtube: https://www.youtube.com/@ProcreateFX/videos


## Getting help {#getting-help}

If you still have questions after reading the manual and watching the tutorial videos, there's three main ways to talk to other Nomad users or the developer of Nomad:

* Visit the forums: [forum.nomadsculpt.com](http://forum.nomadsculpt.com)
* Join the Nomad discord chat: [https://discord.com/invite/8h7BwpRz29](https://discord.com/invite/8h7BwpRz29)
* Contact the developer directly at support@nomadsculpt.com