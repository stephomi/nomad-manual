# ![](/icons/toolbox.webp) Tools {#tools}

![](/images/tools_menu.webp)

::: tip
Jump down to [Tools](#tools-1) for descriptions of the individual tools.
:::

## Overview {#overview}

Tools are selected from the `Toolbox` on the right, and controlled with the `Tool Controls` on the left. Extra settings are found in the `Tool` menu, in the top-right menu.

Brush tools have controls for size and intensity. Selection tools have controls for several selection styles. The bottom of the tool controls has shortcuts for frequently used operations (Smooth, Mask, Hide, Face Group, Gizmo, Color, Alpha).

Nomad's tools are colour coded in the toolbox (turn `Colored tools` off in the [Interface](interface.md) menu for plain labels):

* <span class=brush>**Brush tools**</span> (Clay, Brush, Smooth, Layer, Inflate, DelLayer, Quad Remesher)
* <span class=move>**Move tools**</span> (Move, Drag, Elastic, Nudge)
* <span class=mask>**Mask tool**</span> (Mask)
* <span class=paint>**Paint tools**</span> (Paint, Smudge)
* <span class=flatten>**Flatten tools**</span> (Flatten, Planar, Polish)
* <span class=pinch>**Pinch tools**</span> (Crease, Pinch)
* <span class=stamp>**Stamp tools**</span> (Stamp, VDM)
* <span class=selection>**Selection based tools**</span> where a 2d mask is drawn first, then an operation happens (Trim, Split, Project)
* <span class=creation>**Creation tools**</span> (Tube, Lathe, Insert)
* <span class=transform>**Transform tools**</span> (Transform, Gizmo, Arrange, Lattice, Bend, Conform)
* <span class=misc>**Misc tools**</span> (Face Group, Hide)
* <span class=view>**View tools**</span> (View, Measure, Select)



Many of these tools can be customized with different brush behavior, pressure, textures etc via the [Stroke](stroke.md) menu. 


### Brush controls {#brush-controls}

The left toolbar has sliders for radius and intensity, and then tool category specific controls, explained below.

![](/images/tool_left_panel.webp)

::: tip
The intensity slider for many tools can go above 100%, worth experimenting with!
:::

### Sub mode {#sub-mode}
The button directly below the intensity slider is the `Sub` button. It's label and function will change with every tool, and when pressed will invoke an alternate, usually opposite behavior. Eg for [Paint](#paint) it will invoke an Erase mode, for [Crease](#crease) it will create raised edges rather than creases etc.

By default it functions as a sticky button; ie you can hold it down to temporarily invoke it, when you let go it will be turned off. If you tap it, the sub mode will be permanently activated.

### Shortcuts {#shortcuts}
At the bottom of the left toolbar are shortcuts for [Smooth](#smooth), [Mask](#mask), [Hide](#hide), [Face Group](#facegroup), [Gizmo](#gizmo), [Color](painting.md#pbr-sliders), [Alpha](stroke.md#alpha) . 

By default these all function as sticky buttons; ie you can hold it down to temporarily invoke it, when you let go it will be turned off. If you tap it, that shortcut mode will be permanently activated.

### Selection controls {#selection-controls}

The [Mask](#mask), [Paint](#paint), [Trim](#trim), [Split](#split), [Project](#project), [Facegroup](#facegroup), [Hide](#hide) and [Select](#select) tools all use similar controls for selecting areas of the mesh.

![](/images/tools_shape_selector_panel.webp)

Tap the shape button in the left toolbar (it shows the current shape, `Lasso` by default) to open a popup with the shapes. For the tools that also work with a brush (Mask, Paint, Face Group, Hide), the same popup also holds the stroke types.

* `View` - No shape, the tool does nothing in particular, like the camera mode.
* `Lasso` - A freehand drawn shape
* `Polygon` - An enclosed shape defined by a combination of curves and/or straight lines. See [Shape editing](#shape-editing) below for more info.
* `Curve` - (Project only) - A freehand curve for the projection
* `Path` - (Project only) - A curve defined by points. See [Shape editing](#shape-editing) below for more info.
* `Line` - Drag a line to define a planar segment. By default it will operate on the mesh immediately, change the `Edit` option if you don't want this (long press or swipe on the line icon)
* `Band` - A strip between two parallel guides, with a gradient across it. `Flip` swaps which guide the gradient starts from, and `Extend` sets what happens past the guides:
    * `Extend: Off` - Stop at the band.
    * `Extend: One side` - The far side gets the full value.
    * `Extend: Both` - The near side also continues, with the value at the start of the gradient.
* `Rect` -  Drag a diagonal line, this will define the corners of a rectangle shape. Long press or swipe to reveal the `Edit` option, `Square` to force a square shape, and `Centered` for the first click to be the center of the rectangle.
* `Ellipse` - Drag a diagonal line, this will define the size of an ellipse. Long press or swipe to reveal the `Edit` option, `Circle` to force a circle shape, and `Centered` for the first click to be the center of the ellipse.
* `Shape` - Drag to place a shape from your shape library. The toolbar at the top of the viewport shows the current shape, tap it to pick another one. It's the same library as the [Shape](scene.md#shape) primitive, so you can import your own SVG files.
* `Flip` - invert the shape mask, or the direction of the project tool.

Most tools have an `Edit` option that decides what happens when you finish drawing the shape:
* `Edit: Off` - the operation happens as soon as you release.
* `Edit: On` - the shape stays editable. A green button is drawn next to the shape, which will execute the operation. This allows you to edit the shape, adjust the view, when you're ready to use the shape, press the green button.
* `Edit: Hold` - the operation happens on release, unless you hold at the end of the stroke to keep editing the shape.

### Shape editing {#shape-editing}
Polygon editing and curve editing behave in similar ways:

* To start, drag a line to define 2 points, then drag out from the middle of the line to define a polygon or curve.
* Click on the points to toggle between smooth and sharp. 
* Click and drag on the curve or line sections to create new points.
* To delete a point, drag a point into its neighbor until it turns red.
* The trash icon in the corner of the polygon or path icon will delete the shape.

While a shape is waiting to be validated, a toolbar at the top of the viewport has more options. They depend on the shape:

* Shape library - Replace the shape with one from your library.
* `Edit...` - Open the shape in the [shape editor](scene.md#shape-editor).
* Curve type - How the curve goes through its points, see [curve types](stroke.md#bezier).
* `Screen` - Pin the shape to the screen, so you can move the camera behind it.
* `Move` / `Rotate` / `Scale` - What dragging the shape with 1 or 2 fingers is allowed to change. For example, turn `Scale` off to rotate a shape without changing its size.
* `Offset` - Expand or shrink the shape evenly along its outline.
* `Band` - Turn the outline into a strip of this width. At 0, the whole shape is filled.
* `Join` - The corners of the offset: a negative value bevels them, 0 keeps them sharp, a positive value rounds them.

### Settings menu {#settings-menu}

Many tools have extra settings that are found in the `Tool` menu, in the top right menu. The menu is greyed out for tools that have no extra settings.

![](/images/tools_settings_menu.webp)

## Tools {#tools-1}

|                                                                     |                                                   |                                                                   |                                                         |                                                         |                                                                     |
| :-----------------------------------------------------------------: | :-----------------------------------------------: | :---------------------------------------------------------------: | :-----------------------------------------------------: | :-----------------------------------------------------: | :-----------------------------------------------------------------: |
| ![](/icons/tool_clay.webp)    <br> [Clay](#clay)       | ![](/icons/tool_brush.webp)   <br> [Brush](#brush)     | ![](/icons/tool_move.webp)       <br> [Move](#move)              | ![](/icons/tool_drag.webp)      <br> [Drag](#drag)           | ![](/icons/tool_elastic.webp)   <br> [Elastic](#elastic)     | ![](/icons/tool_smooth.webp)  <br> [Smooth](#smooth)   |
| ![](/icons/tool_mask.webp)    <br> [Mask](#mask)       | ![](/icons/tool_paint.webp)   <br> [Paint](#paint)     | ![](/icons/tool_smudge.webp)     <br> [Smudge](#smudge)          | ![](/icons/tool_flatten.webp)   <br> [Flatten](#flatten)     | ![](/icons/tool_planar.webp)    <br> [Planar](#planar)       | ![](/icons/tool_polish.webp)  <br> [Polish](#polish)   |
| ![](/icons/tool_crease.webp)  <br> [Crease](#crease)   | ![](/icons/tool_pinch.webp)   <br> [Pinch](#pinch)     | ![](/icons/tool_trim.webp)       <br> [Trim](#trim)              | ![](/icons/tool_split.webp)     <br> [Split](#split)         | ![](/icons/tool_project.webp)   <br> [Project](#project)     | ![](/icons/tool_layer.webp)   <br> [Layer](#layer)     |
| ![](/icons/tool_inflate.webp) <br> [Inflate](#inflate) | ![](/icons/tool_nudge.webp)   <br> [Nudge](#nudge)     | ![](/icons/tool_stamp.webp)      <br> [Stamp](#stamp)            | [VDM](#vdm)                                                  | ![](/icons/tool_clearLayer.webp) <br> [Del Layer](#delete-layer) | ![](/icons/tool_tube.webp)    <br> [Tube](#tube)       |
| ![](/icons/tool_lathe.webp)   <br> [Lathe](#lathe)     | ![](/icons/tool_insert.webp)  <br> [Insert](#insert)   | ![](/icons/tool_transform.webp)  <br> [Transform](#transform)    | ![](/icons/tool_gizmo.webp)     <br> [Gizmo](#gizmo)         | ![](/icons/tool_faceGroup.webp) <br> [FaceGroup](#facegroup) | ![](/icons/tool_hide.webp)    <br> [Hide](#hide)       |
| ![](/icons/tool_measure.webp) <br> [Measure](#measure) | [Arrange](#arrange)                                      | ![](/icons/tool_remesh.webp)     <br> [Quad Remesher](#quad-remesher) | ![](/icons/tool_select.webp)    <br> [Select](#select)       | ![](/icons/tool_lattice.webp)   <br> [Lattice](#lattice)     | ![](/icons/tool_view.webp)    <br> [View](#view)       |
| ![](/icons/tool_bend.webp)    <br> [Bend](#bend)       | ![](/icons/tool_conform.webp) <br> [Conform](#conform) |                                                                   |                                                         |                                                         |                                                                     |

------

### ![](/icons/tool_clay.webp) Clay {#clay}
The Clay tool is useful for building up your sculpture. `Sub` will remove material from your sculpture.

![](/videos/tool_clay.mp4)

### ![](/icons/tool_brush.webp) Brush {#brush}
The standard brush. `Sub` will remove material.

![](/videos/tool_brush.mp4)

#### Brush settings {#brush-settings}

* `Stay inside radius` - Vertices never move past the brush radius, so a high intensity can't leave spikes behind. Turn it off for a stronger effect.

### ![](/icons/tool_move.webp) Move {#move}
The area under the brush will stick to the brush, allowing for elastic deformation. The selection is maintained during the move, so if you move the brush away, then move it back where you started, you will see no deformation.

The sub mode is `Normal`, and will move the area under the brush along the surface normal.

This brush is good for both large scale deformation and careful small deformation.

#### Move Settings {#move-settings}

* `Radius (Background)` - How far away from the edge of a model you can be and still sculpt, useful when working on the silouette of an object. Uncheck it to only grab when you start on the model.
* `Same-side vertex only` - Ignore vertices that point in the opposite direction of the deformation.
* `Direction` - Used by the `Normal` sub mode, it decides whether a drag pushes or pulls the surface:
    * `Auto` - Picks one of the two methods below for you, based on the angle of the surface normal.
    * `Normal 3D` - Compares the pointer's position on screen with the surface normal as seen from the camera.
    * `XY` - Uses the pointer's screen position (up/down, left/right) to decide push or pull.
    * `Threshold` - With `Auto`, the angle limit that decides which method is used.
* `Roll speed` - You can twist the grabbed area while moving it: roll two fingers, roll the barrel of your stylus, or hold a modifier key (Alt, Ctrl, Shift or Cmd) while dragging with the mouse. There is one slider each for finger, stylus and mouse; uncheck one to turn that input off.


![](/videos/tool_move.mp4)

### ![](/icons/tool_drag.webp) Drag {#drag}
The area under the brush will stick to the brush, allowing for elastic deformation. Unlike the move brush, the selection is continuously updated during the stroke, so it is possible to make longer, snake like objects, especially when Dynamic Topology is activated.

THe sub mode is `Normal`, and will move the area under the brush along the surface normal.

This brush is good for more loose, gestural shape changes.

#### Drag Settings {#drag-settings}

Drag has the same settings as [Move](#move-settings): `Radius (Background)`, `Same-side vertex only`, `Direction` and `Roll speed`.

![](/videos/tool_drag.mp4)

### ![](/icons/tool_elastic.webp) Elastic {#elastic}
Grab and pull the surface like [Move](#move), but with an elastic deformation: instead of stopping at the edge of the brush, the pull fades smoothly with distance across the object, a bit like stretching rubber. The brush radius sets how wide the pull is.

The sub mode is `Normal`, and will move the area under the brush along the surface normal.

This brush is good for large, soft changes of proportions that stay smooth.

#### Elastic settings {#elastic-settings}

Elastic has the same settings as [Move](#move-settings), except `Same-side vertex only`. `Radius (Background)` is off by default.

### ![](/icons/tool_smooth.webp) Smooth {#smooth}
Smooth the area by averaging the point positions. This tool is highly dependent on the polygon density.
So if you have many polygons, the smoothing will be less effective.

The sub mode is `Relax`, which only smooths the wireframe but tries to retain the geometric details.

#### Smooth settings {#smooth-settings}

![](/images/tool_smooth_settings.webp)

##### Face Group {#smooth-facegroup}

* `Relax` - Will smooth the borders of facegroups. Use intensity greater than 100% to quickly smooth borders. `Auto` will smooth only if facegroup preview is enabled, `No` will disable, `Yes` will enable. 

##### Vertex {#vertex}
* `Preserve volume` - Smooths without shrinking the surface, so repeated smoothing doesn't deflate your shapes.
* `Preserve boundary` - For meshes with open edges, eg a plane, it is possible to smooth out the corners. Enabling this option will keep the vertices on the boundary of the mesh still.
* `Relax` - the same as the relax alternate mode in the left hand toolbar.
* `Uniform smoothing` - Scales the smoothing by the local size of the polygons, so coarse areas don't smooth faster than dense ones. This works best with varying topology density and with a high smoothing intensity value.

##### Painting {#painting}
* `Screen smoothing` - Use this option to get topology independent smoothing, even at high poly counts. `Auto`, `No` or `Yes`.
* `Screen samples` - The quality of the smoothing, higher numbers will be smoother, but slower.

::: tip
Higher polygon densities can require raising the intensity above 100%. Very high values (300%, 500%) can also work well as a sculpting tool, forcing areas to go flat and smooth quickly under the brush, like hitting clay with a mallet!
:::

![](/videos/tool_smooth.mp4)

### ![](/icons/tool_mask.webp) Mask {#mask}
This tool lets you mask vertices. Masked vertices are protected from sculpting or painting. 

The sub mode is `Unmask`, and will erase where the mask has been painted.

Similar to selections in 2d painting programs, masks can be painted with a brush, or made with shape selections (`Lasso`, `Rect`, `Band`...), blurred or sharpened. Pick the brush or the shape in the stroke popup of the left toolbar, see [Selection controls](#selection-controls).

Unlike 2d painting programs, they can also be made via facegroups, and masks can be used to create new geometry via extrusion/extraction style operations. 

![](/videos/tool_mask1.mp4)

When you mask with a shape that stays editable, the `Preview` option of the shape popup shows the mask on the mesh while you adjust the shape. Validate it to keep the mask.

 A toolbar will appear at the top of the viewport with extra controls. 

![](/images/tool_mask_toolbar.webp)

The title of the bar can be tapped to expand/collapse, or the arrow in the top right can be tapped to move it to the top or bottom of the UI.

| Action                                             | Description                                                                                |
| :------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| ![](/icons/circle_cross2.webp) Clear all          | Clear the mask on every object. When other objects are masked too, an extra `Clear` button clears only the selected objects |
| ![](/icons/invert.webp)        Invert             | Invert the mask                                                                            |
| ![](/icons/sharpen.webp)       Sharpen            | Sharpen the mask edge                                                                      |
| ![](/icons/blur.webp)          Blur               | Blur the mask edge                                                                         |
| ![](/icons/outline.webp)       Border             | Mask the open boundary of the mesh, like the edge of a plane or the rim of a hole          |
| ![](/icons/blur.webp)          Blur ->            | Drag right to blur the mask, left to sharpen it                                            |
| ![](/icons/circle_plus.webp)   Grow ->            | Drag right to grow the masked area, left to shrink it                                      |
| ![](/icons/intensity.webp)     Boost ->           | Drag right to strengthen the mask, left to dilute it, without changing its shape           |
| ![](/icons/dig.webp)           Cavity ->          | Rebuild the mask from the surface curvature: drag right so only the cavities stay paintable, left so only the bumps do |
| ![](/icons/culling.webp)       Front              | Toggle to only mask front facing vertices                                                  |
| ![](/icons/eye_open.webp)      Visible            | With shapes, toggle to ignore vertices hidden behind other surfaces                        |
|                                 Convert            | Convert the mask to a facegroup                                                            |
| ![](/icons/group_to_mask.webp) On tap (facegroup) | When enabled facegroups will be shown, tapping a facegroup will mask it                    |
|                                 On tap (mask)      | When enabled tapping an 'island' of mask or unmasked polygons will flood fill that island. |
| ![](/icons/connect.webp)       Connected          | When enabled only allow mask strokes to affect connected topology.                         |

##### Mask Quick gesture {#mask-quick-gesture}
You can perform zbrush-style gestures while holding the quick masking button in the left toolbar:
| Action  | Gesture (hold lower-left shortcut) |
| :-----: | :--------------------------------: |
| Invert  | Tap on the background              |
| Clear   | Drag on the background             |
| Blur    | Tap on masked area                 |
| Sharpen | Tap on unmasked area               |


#### Mask settings {#mask-settings}
![](/images/tool_mask_settings.webp)

![](/videos/tool_mask2.mp4)

The Mask settings are mainly used to create geometry from the mask. The tabs at the top pick the operation: [Extract](#extract), [Split](#split-mask) or [Carve](#carve). The options below them change with the operation.

* `Preview` - Show what the new geometry will look like while you adjust the settings.
* `X-Ray` - Which objects are drawn in x-ray during the preview: `None`, `Unselected`, `Selected` or `All`.

##### Extract {#extract}
* `Extract` - Create the extracted geometry as a new object.
* `Closing action` - How the extracted shape is closed. `None` will duplicate the masked polys into a new shape and leave it open. `Fill` will do the same, and fill and smooth the hole on the back (don't use it on flat surfaces). `Shell` will close the shape using the `Height` value, and is the default.

::: tip

If preview is enabled with x-ray, clicking the Extract button can be confusing at first. Because the menu is active, it will try and preview an extraction on your new shape, and xray the original surface. However because you have no mask on the new surface, it can't preview the extraction, and Nomad will warn you 'Nothing to Extract!'. 

This is normal, close the mask settings menu to view the new shape and the original, and select the original surface again if you need to clear the mask or draw new masks.
:::

##### Split {#split-mask}
* `Split` - Will extract both the masked AND unmasked regions into new shapes. 
* `Closing action` (masked) - How the masked part is closed, with the same `None`, `Fill` and `Shell` choices as Extract.
* `Closing action` (unmasked) - How the unmasked part is closed, with the same choices.

##### Carve {#carve}
* `Carve` - Behave as if you had trimmed into the surface by the `Height` amount, like cutting a section of orange peel. The `Height` can't be 0.

##### Height {#thickness}
* `Height` - The height of the extracted shape. The Plus/Minus button lets you cycle between an outwards extrusion, or inwards, or both sides. 

##### Smoothness {#smoothness}
When active, will smooth the extracted shape, it works better with higher polygon counts. 
* `All` / `Borders only` - Smooth the whole shape, or only its borders, leaving the top surface shape alone.
* `Iterations` - With `All`, the amount of smoothing applied. High values will produce very smooth curved edges, but will start to drift from the mask shape.
* `Wall` - With `Borders only`, the amount of smoothing on the walls. Its button switches between Relax, which keeps the hard corners, and Smooth, which also rounds them.
* `Interior` - With `Borders only`, how much the top surface is evened out. Its button switches between Relax, which keeps the sculpted details and only evens out the extrusion direction (so details stop creating spikes), and Smooth, which smooths the surface itself.

##### Sides {#edge-loop-side}
* `Straight` - Plain walls on the sides of the extracted shape.
* `Bevel` - (Extract with `Shell` only) A sloped rim on the front edge. `Bevel` sets its width, in % of `Height` or in world units (the button next to it switches), `Bevel divisions` subdivides it (`Auto` by default), and a curve lets you shape its profile.
* `Profile` - Shape the walls with a profile curve, with a `Width` in % of `Height` or in world units.
* `Corners` - (`Bevel` and `Profile`) The small button next to the width keeps the corners of the outline sharp along the rim, instead of rounding them.
* `Mask` - The height follows the mask: blurred parts of the mask get a lower height, allowing for soft and varying height shapes.
* `Wall divisions` - The number of edge loops on the sides. With `Auto`, Nomad picks the number of divisions that make square polygons matching the polygons of the masked area.



### ![](/icons/tool_maskSelector.webp) Selection Mask {#selection-mask}
The Selection Mask (SelMask) tool is now part of the [Mask tool](#mask). To mask with shapes instead of a brush stroke, pick a shape (`Lasso`, `Polygon`, `Rect`...) in the stroke popup of the Mask tool, see [Selection Controls](#selection-controls).

The sub mode `Unmask` works with shapes too, and will erase the mask inside the shape.

![](/videos/tool_selector_mask.mp4)

### ![](/icons/tool_paint.webp) Paint {#paint}
Apply color and material properties. To learn more about material you can visit the [Painting](painting.md) section.

The sub mode is `Erase` and will remove paint.

Besides the brush strokes, Paint can also fill shapes (`Lasso`, `Rect`, `Band`...), see [Selection controls](#selection-controls).

#### Paint gradient {#paint-gradient}
With shapes, the paint can change across the shape. The stroke popup has:

* `Gradient` - A curve that sets how the paint fades across the shape. With `Band`, you can mirror the curve around the middle: edit one half, the other half follows.
* `End material` - Blend to a second material, instead of fading out. The button next to the title copies your current paint material into it.
* `Extend` - Keep going past the outline: the surface around the shape gets the end material.

#### Paint settings {#paint-settings}
* `Layer filtering` - This functions like the layer alpha lock in photoshop or procreate. If you're painting on a layer, when this is enabled, you can only modify where paint already exists; unpainted areas will be protected. It is only available when a layer is selected.

![](/videos/tool_paint.mp4)

### ![](/icons/tool_smudge.webp) Smudge {#smudge}
Smudge color and material proprties. The smudge settings menu contains a `Quality` slider, lower values mean faster strokes.

![](/videos/tool_smudge.mp4)


### ![](/icons/tool_flatten.webp) Flatten {#flatten}
Flatten the area by projecting the points onto the average plane.

The sub mode is `Fill` and will define a plane set by the highest point, and tend to pull points up.

#### Flatten settings {#flatten-settings}

* `Lock plane direction` - Use the plane direction calculated at the first click. By default this is disabled.
* `Lock plane origin` - Use the first click as the center of the plane. By default this is disabled, and it can only be enabled together with `Lock plane direction`.

When either or both of these are disabled, the flatten can be gradually deepened or the plane angle altered by using long strokes that move over different depths and curvatures. This in conjunction with the area sampling options of the brush menu can offer very precise control.

::: tip
When working in ears of high curvature, eg trying to flatten the cheeks but the tool keeps affecting the sides of the nose, try creating a mask to protect areas the flatten brush shouldn't affect.
:::

![](/videos/tool_flatten.mp4)


### ![](/icons/tool_planar.webp) Planar {#planar}
Make points planar by projecting onto the average plane, but with less buildup than the flatten brush. This creates cleaner hard-edge surfaces. Quick strokes will push and pull on the surface more, slower strokes that start from already planar areas and work out will maintain the plane more.

The sub mode is `Fill` and will define a plane set by the highest point, and tend to pull points up.

Planar is actually the same tool as `Flatten`, but with `Lock plane direction` enabled, meaning it will tend to make more stable, hard edged surface, while flatten can be more sculptural and used to create semi-flat areas.

![](/videos/tool_planar.mp4)

### ![](/icons/tool_polish.webp) Polish {#polish}
Another member of the Flatten family, set up to polish surfaces into clean planes. It is the same tool as `Flatten`, with different [Stroke](stroke.md) defaults: `Trail`, `Area Normal Filter` and `Depth filter` are enabled.

The sub mode is `Fill`, like Flatten.

Polish has the same settings as [Flatten](#flatten-settings): `Lock plane direction` and `Lock plane origin`.

### ![](/icons/tool_crease.webp) Crease {#crease}
Crease tools can be useful to sculpt small cuts or dents.

The sub mode is `Invert`, and will create a raised crease.

#### Crease Settings {#crease-settings}

* `Pinch factor` - How much to pull vertices sideways towards the brush. If pinch is at 1, and offset at 0, the surface won't have any depth changes, just topology changes, pulling edges towards the stroke.
* `Offset factor` - How much to push/pull vertices in depth. If pinch is at 0, and offset at 1, deep creases or raised dents will be made, but will look jagged because not enough geo is pulled towards the crease to define the sides or the bottom of the crease accurately.

![](/videos/tool_crease.mp4)

### ![](/icons/tool_pinch.webp) Pinch {#pinch}
This tool can be used to sharpen edges.

The sub mode is `Invert` and will spread vertices apart.

![](/videos/tool_pinch.mp4)


### ![](/icons/tool_trim.webp) Trim {#trim}
The Trim tool works by removing a chunk of your mesh, and gives options for how to process the gap left behind. It uses the [Selection controls](#selection-controls) to define the trim.

The sub mode is `Flip`, and will invert the shape, so the other side is removed.

::: tip
Because this tool projects from the camera, you will get a warning if the camera is in perspective mode.

In orthographic mode the cut made through the mesh is parallel to the view, which is what people usually expect. When done with a perspective camera, the cut will look different on the far side of the object vs the near side.
:::

#### Trim settings {#trim-settings}

The settings are grouped under `Hole filling`:

* `Stroke painting` - If paint is enabled in the paint menu, the patched region will be filled with the currently selected color.
* `Boolean` - fill the hole of the trim using a quad poly region. The filled region will be flat.
* `Legacy` - fill the hole of the trim with a triangulated region. The filled region will be flat.
* `Fill` - fill the hole with a triangulated region. The filled region will be a curved surface, like the film of a soap bubble.
* `None` - do not fill the hole.

With `Boolean`, the `Detail` section has:

* `Shape` - The approximate size of the quads and triangles used on the shape side of the trim.
* `Holes` - The approximate size of the triangles or polys used on the filled hole of the trim. The link button next to `Detail` keeps it in sync with `Shape`, unlink it to set it on its own.
* `Preserve topology` - Do not smooth and simplify the cut boundary, keeping the original mesh topology near masked and hidden faces.

With `Legacy`:

* `Detail` - The approximate size of the triangles used on the trim.
* `Hole smoothing` - How much the triangles are relaxed on the filled area.
* `Threshold epsilon` - A value that can be adjusted to improve the legacy hole filling algorithm.

With `Fill`:

* `Detail` - The approximate size of the triangles used on the trim.

![](/videos/tool_trim.mp4)

### ![](/icons/tool_split.webp) Split {#split}
Similar to the [Trim](#trim) tool, except that while Trim discards the selection, Split will keep the selection as a new object.

The sub mode is `Divide`: every piece is kept as its own object, so overlapping shapes (for example with symmetry) are cut into separate parts instead of being joined into one. It is only available while symmetry is on.

#### Split settings {#split-settings}

Split has the same `Hole filling` settings as [Trim](#trim-settings): `Stroke painting`, the `Boolean`, `Legacy`, `Fill` and `None` methods, and their `Detail` options.

![](/videos/tool_split.mp4)


### ![](/icons/tool_project.webp) Project {#project}
The Project tool looks like the [Trim](#trim) tool, but it does not delete or create any geometry, it just moves verticies to conform to the selection.

![](/videos/tool_project.mp4)

::: tip
If you use Project while in a layer, you can blend between the original and the projected shape with the layer slider.
:::

### ![](/icons/tool_layer.webp) Layer {#layer}
Raise the surface, but limit the height.

If you keep the pencil down and keep brushing over an area, Layer will raise to a certain height then go no further, vs other tools that will keep accumulating height.

Note that by default the limit is only set per stroke! If you start a new stroke, it will build from the new surface height.

To set a constant maximum height acrosss many strokes, use the Layer tool with Nomad's [Layers](layers.md) system.

Create a layer, and use this tool. The maximum height is now set from the layer, so you can apply many brush strokes and the height will always be the same.

`Sub` will use a minimum depth, creating grooves.

#### Layer Settings {#layer-settings}

* `Use layer data` - When active, and when a layer is selected, use the layer data to set the maximum height. A warning reminds you when no layer is selected.
* `Inflate` - When active adjust the direction that layer works to get smoother results.
* `Relax (Normal)` - With `Inflate` enabled, the amount of smoothing applied to the normals.

![](/videos/tool_layer.mp4)


### ![](/icons/tool_inflate.webp) Inflate {#inflate}
Move the vertices along their own normals. `Sub` will move vertices along their inverted normal.

#### Inflate Settings {#inflate-setings}
* `Relax (Normal)` - The amount of smoothing applied to the normals.

![](/videos/tool_inflate.mp4)




### ![](/icons/tool_nudge.webp) Nudge {#nudge}
Move or 'smear' points in the direction of the stroke.

The sub mode is `Fold`, and will push a fold of material along the stroke: a bulge ahead of the brush, a dip behind it.

#### Nudge settings {#nudge-settings}
* `Smooth` - How much the area under the brush is smoothed while you nudge it, which keeps the smeared surface clean.

![](/videos/tool_nudge.mp4)


### ![](/icons/tool_stamp.webp) Stamp {#stamp}

Click and drag to raise an area of the sculpt in the shape of the selected Alpha.

This is simply the [Brush tool](#brush) with a [stroke type](stroke.md#stroke) set to `Anchor radius`. 

`Sub` will push the stamp in rather than pull it out from the surface.

::: tip
Stamp usually works best with high resolution geometry. If you search online for 'wrinkles alpha', 'pores alpha', 'scales alpha' etc, these alpha textures and Stamp can be a great way to add organic detail to a character sculpt.

The two stroke modes are useful for different things. 

* `Anchor radius` has a set *height*, dragging adjusts the width and rotation of the stamp. Good for skin textures where they need to be of the same depth/height, but different rotations and scales to hide repeating patterns.
* `Anchor intensity` has a set *width*, dragging adjusts the rotation and height of the stamp. Good for rivets, where they all have to be the same size, but different rotations and heights. 

:::

![](/videos/tool_stamp.mp4)

### ![](/icons/tool_vdm.webp) VDM {#vdm}

Stamp a vector displacement map (VDM). Unlike an alpha, which can only push the surface up or down, a VDM stores a full 3d shape, so it can stamp overhangs like ears, horns or curled leaves. It works like [Stamp](#stamp), with the same `Anchor radius` and `Anchor intensity` stroke modes.

`Sub` (`Invert`) will flip the depth of the stamp, to press it into the surface like a mold.

The VDM itself is picked in the [Alpha](stroke.md#alpha) menu, which also has a `Height` slider to scale only the height of the stamp, leaving its sideways displacement unchanged.

The `Create` button in the left toolbar lets you make your own stamps:

* `New VDM...` - Adds a plane set up for VDM sculpting. Sculpt your shape on it, then bake it with `Topology -> Bake -> VDM`: Nomad adds the new stamp to the VDM library and selects it.
* `Capture VDM` - (Experimental) Drag on the surface of a model to grab that area and turn it into a VDM stamp. `Tolerance` smoothly flattens the border of the capture.

::: tip
Avoid DynTopo when sculpting a VDM plane, it damages the plane's UVs and distorts the stamp. Keep the sculpt away from the border of the plane too, or the stamp will show a hard edge.
:::

#### VDM settings {#vdm-settings}

* `Blend` - How smoothly overlapping stamps merge on the active [layer](layers.md#layers). 0% keeps a sharp seam, higher values soften the transition.

### ![](/icons/tool_clearLayer.webp) Delete Layer {#delete-layer}
This tool can reset layers locally, you need an active layer otherwise nothing will happen. It erases the sculpted data of the layer, and its paint too when painting is enabled.

The sub mode is `Invert`, and will slightly strengthen the layer instead of erasing it.

![](/videos/tool_delete_layer.mp4)


### ![](/icons/tool_tube.webp) Tube {#tube}
Create a tube by drawing a curve. 
![](/images/tool_tube_new.webp)

Once the tube is created, the path can be edited in 3d space using similar controls to the standard [Shape editing](#shape-editing) and curve editing tools. 

![](/videos/tool_tube.mp4)

#### Tube left toolbar {#tube-left-toolbar}

![](/images/tool_tube_left_toolbar.webp)

The left toolbar has the following options:

* `Sync` - If the current tube is instanced, and there are child nodes of the tube that differ between the instances, this will resync them.
* `Snap` - When active, the curve and path modes will snap onto other objects as you draw. When inactive, the first point will snap, then the rest of the tube will be drawn at that depth.
* `Conform` - How closely the tube follows the surface when it snaps. Lower values ignore small bumps.
* `Offset` - Set the depth of the snap; 0% will have the middle of the tube cross section snap to the surface, positive values will lift it from the surface, negative values will lower it. 100% is equal to the tube's radius.
* `View` - No drawing mode, so you can move the camera freely.
* `Curve` - Freeform sketch a tube. It has a small flyout menu:
    * `Edit` - What happens when you finish the stroke, see [Selection controls](#selection-controls): create the tube at once, keep the curve editable with a green validate circle next to it, or `Hold` at the end of the stroke to keep editing.
    * `Closed` - make the tube into a loop.
    * `Keep drawing` - After validating a tube, stay in the tool to draw the next one.
    * `Accuracy` - How many curve points will be used to convert the drawn path into a tube. 0% will use the lowest number of points, but will miss small curvature path changes. 100% will be very accurate, and use many points.
* `Path` - Create a tube by clicking to define curve points. Tap the green circle to validate the path. It has a small flyout menu:
    * `B-spline` - An alternate curve drawing method where curve points usually don't sit directly on the curve, but can make smoother results than the default method.
    * `Closed` - make the tube into a loop
    * `Screen` - When active, the path is 'pinned' to the screen, allowing you to move the view and the object, and the path stays in place. When inactive, the path is part of the 3d scene, and it will move with the camera and objects.
* `Cross` - The curve becomes a ring around the shape, cut through its two points along the direction you were looking from.

##### Tube top toolbar {#tube-top-toolbar}
![](/images/tool_tube_toolbar.webp)
When a tube is selected, a toolbar will appear at the top of the viewport with extra controls. Click the title of the toolbar to collapse/expand the toolbar, and click the arrow in the top right to move the toolbar to the top or bottom of the viewport.

* `Validate` - bake the tube into regular polygons so it can be sculpted.
* `Edit` - display the curve points so they can be manipulated
* `Mirror` - add a mirror repeater as a parent of this curve
* `Snap` - snap the curve to nearby surfaces. The popup sets what the curve does between its points:
    * `Points` - Only the control points snap to the surface.
    * `Normal` - The whole curve stays on the surface, pushed onto it along the surface normal.
    * `View` - The whole curve stays on the surface, pushed onto it along the direction you were looking from when you drew it.
    * `Cross` - The curve becomes a ring around the shape, cut through its two points.
* `Conform` - With `Snap`, how closely the curve follows the surface. Lower values ignore small bumps.
* `Closed` - Join the start and end of the curve to form a loop
* `Curve type` - How the curve goes through its points: `Catmull-Rom`, `B-spline`, `Bevel` or `Bézier`, see [curve types](stroke.md#bezier).
* `Cap` - Cycle between caps on both ends of the tube, or the start or end, or no caps.
* `Hole` - Add thickness to the tube, converting it into a pipe. Cycle between having a hole at both ends, at only the end, or no holes. 
* `Radius` - Cycle between a uniform radius, a radius at the start and end, or a radius per curve point. These are edited with orange handles on the curve.
* `Rotate` - Cycle between no twist, a uniform twist, a twist at the start and end, or a twist per curve point. These are edited with pink handles on the curve.
* `Profile` - Cycle between no profile (so a circle profile), a uniform profile, a profile at the start and end, or a profile per point.
* `Profile edit` - Display a profile editor. This functions similar to the [Shape editing](#shape-editing) tools, can save and load profile presets, and has a toggle to allow you to edit the profile in 3d space.
* `Spiral` - Wind the tube around its curve, as a spring, a rope or a braid. The popup has:
    * `Twist` - How many turns it makes along the curve.
    * `Spin` - Rotate the whole spiral around the curve.
    * `Spread` - The distance between the spiral and the curve.
    * `Strands` - The number of strands. `Pack` sizes them so they fit against each other.
    * `Rope`, `Ribbon`, `Braid`, `Sleeve` - How the strands are laid out: twisted together, side by side, or woven into a flat or a round braid.
    * `Core` - (`Rope` and `Sleeve`) Fill the middle with a straight tube.
    * `Depth` and `Hardness` - (`Braid` and `Sleeve`) How far and how sharply the strands go over and under each other.
* `X Divisions` - the number of divisions around the tube, 4 divisions will make a square tube for example. 
* `Constant density` - when active, will keep the polygons square. when disabled, will allow you to set `Y divisions` along the length of the tube.
* `...` - Tube settings menu.

#### Curve point delete toggle {#curve-point-delete-toggle}

![](/images/tool_tube_delete_toggle.webp)

Below the toolbar is a curve point delete toggle. When you drag a curve point near another, it will turn red, indicating that if you let go, the point will be deleted. If you are doing small edits and you do not want to delete points, this button will disable the point delete behavior.



#### Tube settings {#tube-settings}
* `Primitive` - buttons to allow you to enable/disable UV's, or to validate the tube.
* `Avoid folds` - Squash the inner side of tight bends, so the tube doesn't fold over itself.
* `Post subdivision` - a shortcut to set the multiresolution level before validating. Each level then has a small button that sets how it is subdivided, see [Post subdivision](scene.md#post-subdivision).
* `Division X` - same as X Divisions in the toolbar.
* `Division Y` - same as Y Divisions in the toolbar.
* `Curve (Repeater)` - convert the tube into a [Curve Repeater](scene.md#curve)

::: tip
Divisions at 4 and Post subdivision at 3 will make smooth round tipped tubes, good for worms, snakes, body parts.
:::


### ![](/icons/tool_lathe.webp) Lathe {#lathe}
Create a revolution surface by drawing a curve.

This tool is great for shapes like vases, wineglasses.

![](/videos/tool_lathe.mp4)

#### Lathe left toolbar {#lathe-left-toolbar}

![](/images/tool_lathe_left_toolbar.webp)

The left toolbar has the following options:

* `Sync` - If the current lathe is instanced, and there are child nodes of the lathe that differ between the instances, this will resync them.
* `Fixed` - When enabled, the center of the lathe is fixed and displayed on screen. This center line has edit points that can be adjusted. When disabled, the center of the lathe will dynamically update to match to the start and end of the drawn curve.
* `View` - No drawing mode, so you can move the camera freely.
* `Curve` - Draw the lathe profile in one stroke. It has a small flyout menu:
    * `Edit` - What happens when you lift the pencil, see [Selection controls](#selection-controls): create the lathe at once, keep the curve editable with a green circle next to it to create the lathe, or `Hold` at the end of the stroke to keep editing.
    * `Closed` - Join the start and end of the curve to form a loop
    * `Keep drawing` - After validating a lathe, stay in the tool to draw the next one.
    * `Accuracy` - How many curve points will be used to convert the drawn path into a tube. 0% will use the lowest number of points, but will miss small curvature path changes. 100% will be very accurate, and use many points.
* `Path` - Create a lathe by clicking to define curve points. Tap the green circle to validate the path. It has a small flyout menu:
    * `B-spline` - An alternate curve drawing method where curve points usually don't sit directly on the curve, but can make smoother results than the default method.
    * `Closed` - make the tube into a loop
    * `Screen` - When active, the path is 'pinned' to the screen, allowing you to move the view and the object, and the path stays in place. When inactive, the path is part of the 3d scene, and it will move with the camera and objects.

#### Lathe top toolbar {#lathe-top-toolbar}
![](/images/tool_lathe_top_toolbar.webp)

When a lathe is selected, a toolbar will appear at the top of the viewport with extra controls. Click the title of the toolbar to collapse/expand the toolbar, and click the arrow in the top right to move the toolbar to the top or bottom of the viewport.

* `Validate` - bake the lathe into regular polygons so it can be sculpted.
* `Edit` - display the curve points so they can be manipulated
* `Mirror` - add a mirror repeater as a parent of this lathe
* `Snap` - snap curve points to nearby surfaces
* `Stable` - When enabled, the curve profile will be parented to the center line of the lathe. When disabled, the center line can be edited and will not move the curve, allowing for more complex shapes.
* `Focus` - Will rotate the view to see the curve profile perfectly flat to camera.
* `Closed` - Join the start and end of the curve to form a loop
* `Cap` - If Closed is disabled, cycle between caps on both ends of the tube, or the start or end, or no caps.
* `Hole` - Add thickness to the lathe, converting it into a pipe. Cycle between having a hole at both ends, at only the end, or no holes. 
* `Curve type` - How the curve goes through its points: `Catmull-Rom`, `B-spline`, `Bevel` or `Bézier`, see [curve types](stroke.md#bezier).
* `X Divisions` - the number of divisions around the lathe, 4 divisions will make a square profile lathe for example. 
* `Constant density` - when active, will keep the polygons square. when disabled, will allow you to set `Y divisions` along the length of the tube.
* `...` - Lathe settings menu.

#### Lathe settings {#lathe-settings}
* `Primitive` - buttons to allow you to enable/disable UV's, or to validate the lathe.
* `Post subdivision` - a shortcut to set the multiresolution level before validating. Each level then has a small button that sets how it is subdivided, see [Post subdivision](scene.md#post-subdivision).
* `Division X` - same as X Divisions in the toolbar.
* `Division Y` - same as Y Divisions in the toolbar.
* `Curve (Repeater)` - convert the curve profile into a [Curve Repeater](scene.md#curve)

### ![](/icons/tool_insert.webp) Insert {#insert}
Place an object on the surface of another. In use it is similar to the stamp tool, but for full 3d shapes.

Pick what to insert from the toolbar at the top of the viewport, then click-drag on any surface: the object lands where you click, the drag will set the size. While you drag, Insert hands over to [Transform](#transform), so its buttons show in the left toolbar.

#### Insert presets {#insert-presets}

The first button of the toolbar shows what you're about to insert. Tap it to open the presets, which hold both the [primitives](scene.md#primitives) and your own meshes:

* `Save as preset` - Save the selected object, so you can insert it in any project.
* Import - Add mesh files from your device. ZBrush `.zbp` brushes work too.
* `Rename` / `Delete` - Manage your own presets.
* `Insert as instances` - Drops of the same saved mesh share their geometry: sculpting one changes them all.

::: tip
If you come from ZBrush, a saved mesh works like an Insert Mesh (IMM) brush.
:::

#### Insert toolbar {#insert-toolbar}

* `Clone` / `Instance` - Insert a copy or an instance of the selected object, instead of a preset.
* `Surface` / `Vertex` - Snap onto the surface, or onto the nearest vertex.
* `Sync` - When the target object is instanced, the new object is added on all the other instances too.
* `Keep inserting` - Stay in Insert after each drop, ready to place the next one.

#### Clone and instance {#insert-clone}

In Instance mode, dragging will create and slide a new instance over the surface. The size will be duplicated from the first shape, in this way you can place many same-sized instances of an object over other surfaces.

You don't have to just insert primitives! Select *any* shape in the outliner, if Insert is in Instance or Clone mode, you can drag copies of the selected object over any other surface.

If an object has a custom pivot, then it will be used as an anchor point. See video below.

The presets also have `View`, to move the camera without inserting anything.

![](/videos/tool_insert.mp4)

### ![](/icons/tool_transform.webp) Transform {#transform}
Move/Rotate/Scale a model directly with 1 and 2 fingers, usually over the surface of another object.

The left toolbar has these buttons:

* `Clone` / `Instance` - Make a copy or an instance of the object, see the [Gizmo](#left-menu-toolbar) toolbar.
* `Move` - Single finger drag will move the object. When snap is active, this will slide the object along the surface under your finger.
* `Rotate` - Single finger drag will rotate the object. When snap is active, will rotate around the normal of the surface under your finger.
* `Scale` - Single finger drag will scale the object.

A toolbar at the top of the viewport has:

* `Target` - Whether the tool moves the object, its group, or its vertices, the same as for the [Gizmo](#left-menu-toolbar).
* `Snap` - snap the model onto other surfaces.
* `Surface` / `Vertex` - With `Snap`, snap onto the surface, or onto the nearest vertex.

Transform can be used to operate 2 of these modes quickly by using 2 fingers:

* Drag an object to place it. Stop moving your first finger, but don't lift it from the screen.
* Touch your second finger on the screen while keeping the first finger down. As the second finger is dragged, the object will scale.
* Lift the second finger, and continue to drag the first finger, the object will be in move mode again.

You can also change the second mode with a second finger tap gesture:

* Drag the object to place it, stop moving, but don't lift your finger from the screen.
* Tap your second finger while holding the first finger down
* The tool is swapped to rotation mode. Drag your first finger to set the rotation.
* Tap the second finger as before, the tool is swapped back to move mode.

This presents a fast workflow for cloning objects over another, eg rocks over a landscape. Notice that the clone button is also in the left toolbar for easy access:

* Use the transform tool to move a rock into place.
* Let go, press the clone button
* Move this rock, rotate/scale as needed
* Let go, press the clone button
* Move this rock, repeat.

![](/videos/tool_transform.mp4)

### ![](/icons/tool_gizmo.webp) Gizmo {#gizmo}
This tool lets you move, rotate and scale objects, and alter pivots of objects.

The viewport handle has the following features:

* `Move` - Drag on the line+arrow to move on X/Y/Z. Drag on the peach dot in the middle of the gizmo to translate freely in screen-space. Click on the red, green, blue squares to translate on the X/Y/Z planes.
* `Rotate` - Drag on the red/green/blue circles to rotate on X/Y/Z. Drag the sphere within the circles to free rotate.
* `Scale` - Drag on the outer red/green/blue cubes to scale on X/Y/Z. Drag on the red/green/blue flattened balls to scale two axes at once. Drag on the orange corner to scale uniformly. In the [settings](#gizmo-settings) you can move this corner, or replace it with a ring around the gizmo.

![](/images/tool_gizmo.webp)

#### Nodes and vertices {#nodes-and-vertices}

Every object in Nomad is made of a node and vertices:

* `Node` - The 'handle' of the object, which stores its translation, rotation, scale, called its transformation matrix.
* `Vertices` - The points that define the surface of an object, they store position and paint information.

If you have a simple box made up of 8 vertices, you could translate it by modifying its transformation matrix, or by modifying the vertex positions. When sculpting you usually want to modify the vertices, when moving objects with the gizmo, you usually want to modify the node. Nomad lets you do both. 

#### Gizmo toolbars {#left-menu-toolbar}

The left hand toolbar has:

* `Clone` - Make a standalone copy of the current object, which can be dragged away with the gizmo.
* `Instance` - Make an instance copy of the current object. The objects are linked, so sculpting changes on one object will appear on all the instanced objects.
* `Pivot` - (Lock icon, in place of the `Sub` button) When enabled, the gizmo can be moved and rotated without moving the object. Like `Sub`, hold it for a quick change, or tap it to keep it on.

A toolbar at the top of the viewport has the other controls:

* `Target` - Will set if the gizmo will affect the node or the vertices of an object:
    * `Auto` - The default, it works like `Group`, but if the mesh has masking or symmetry is enabled, it works like `Vertex`.
    * `Vertex` - Apply the transform on the vertices, taking masking and symmetry into account. It doesn't work on unvalidated primitives, and instances are affected too.
    * `Object` - Move only the current object, ignoring symmetry and masking. Child objects remain stationary.
    * `Group` - Move the object and the rest of its hierarchy, ignoring symmetry and masking.
    * `Instance` - (Object and Group) The same, but every instance of the object moves along.
* `Pivot` - A popup to quickly place the pivot, explained [below](#pivot).
* `All` / `Move` / `Rotate` / `Scale` - Show all the gizmo handles, or only the move, rotate or scale ones.
* `Pin` - By default the gizmo will move to the pivot of the selected object. When pin is enabled, the gizmo will stay where it currently is.
* `Align` - Toggle the pivot being aligned with the current object, or being aligned with the world.
* `Snap` (rotation) - Enable rotation values being snapped to increments, the snap value is displayed and can be edited when snap is active. Its `Magnet` option makes the rotation stick to a step as it crosses it, then move freely again; turn it off to jump from step to step.
* `Snap` (translation) - Enable translation values being snapped to increments, the snap value is displayed and can be edited when snap is active.

#### ![](/icons/reset.webp) Pivot {#pivot}
The `Pivot` popup in the top toolbar allows quick pivot changes. The position and orientation of the pivot drive the gizmo.

**Reset** 
* `Auto` - Center of the object, aligned to its transform.
* `Center` - Move the pivot to the center of the object, keeping its orientation.
* `Bottom` - Move the pivot to the bottom center of the object. Tap again to use the world bounding box instead.
* `Top` - Move the pivot to the top center of the object. Tap again to use the world bounding box instead.
* `Object` - Move the pivot to the origin of the object, aligned to its transform.
* `Mask` - Move the pivot to the center of the unmasked region. Tap again to switch to the masked region.
* `Align` - Reset the rotations to be aligned to the world, keeping the position.
* `View` - Align the pivot to the current view, keeping the position. It doesn't follow the camera afterwards.

**On tap (Pivot mode)**

Only active while `Pivot` is on, it sets what happens when you tap once on the mesh surface:
* `None` - do nothing when the object is tapped
* `Normal` - Move and rotate the pivot to align to where the surface is tapped
* `First` - Move (but don't rotate) the pivot to where the surface is tapped
* `Medial` - Move the pivot to the middle of the object, under where the surface is tapped.

#### Gizmo settings {#gizmo-settings}

![](/images/tool_gizmo_settings.webp)

* `Shaded` - draw the arrows, rings and scale handles with soft lighting, like the navigator cube
* `Compact` - toggle the gizmo layout to put the extra handles outside or inside the rotation sphere
* `Widget size` - the size of the gizmo
* `Thickness` - the size of the lines on the gizmo
* `Opacity` - the opacity of the gizmo
* `Opacity while dragging` - the opacity of the other handles while you drag one. At 0% they disappear, so you can see your model
* `Two-axis scale` - show the handles that scale two axes at once. When hidden, the uniform scale corner sits closer to the gizmo
* `Uniform scale` - how the uniform scale handle looks:
    * `Corner` - Small corner handles that stay at a fixed place around the gizmo. `Position` picks which of the 4 corners are shown.
    * `Ring` - A large ring around the gizmo.

-----

* `Tangent roll threshold` - Control how the rotation UI behaves when dragging on the circle handles to rotate on X/Y/Z. If this value is 0, rotating works like a dial, drag the gizmo in circles. If this value is 90, rotating works like pulling the string of a yo-yo; drag in a straight line towards or away from where you first clicked. Values between 0 and 90 will do a combination of both; below the value will be the linear move, above the value will be circular move.
* `Numerical input` - when enabled, a single tap on the gizmo will pop up a window to enter an exact value for the tapped widget axis.

::: warning
The [Gizmo](#gizmo) and [Transform](#transform) tools use their own symmetry checkbox, separate from the sculpting symmetry!

By default this symmetry is turned off.
:::

##### Matrix {#matrix}
The exact transform values of the object are not in the Gizmo settings any more: they moved to the `Transform` menu, in the top right menu. Its `Matrix` section has:

* ![](/icons/target.webp) `Move origin` - Move the object so that it's pivot is at the center of the scene, called the origin.
* ![](/icons/bake.webp)  `Bake` - Freeze the object where it currently is, and set the translate/rotate values to 0, scale to 1.
* ![](/icons/bake.webp) -> ![](/icons/tool_gizmo.webp) `Pivot` - Bake the pivot: make the matrix values correspond to where the gizmo handle is in the world.
* ![](/icons/reset.webp) `Reset` - A shortcut that sets the translation values to 0, rotation values to 0, scale to 1, moving and rotating the object.

::: tip Bake vs bake to pivot
Create a box, select the Gizmo tool, open and pin the `Transform` menu. By default the translation and rotation are 0, scale is 1.

Enable pivot mode, move the handle to one side, disable pivot mode. The pivot has changed, but note that the translation values are still 0. 

If you want to see where the pivot *really* is, click the bake `Pivot` button. Now the translation values update. Note the box doesn't move during this operation, nor in pivot mode.

Move and rotate the box somewhere, then tap `Move Origin`. It moves the object so that its pivot is at the center of the world, but leaves the rotation unchanged.

Click `Reset`, and the rotation will be set to 0 as well.

Move and rotate the box again, this time click `Bake`. The pivot stays where it is, the box stays where it is, but the translation and rotation values are set to 0.

Practice this a few times! Get an understanding that the pivot values are hidden, Nomad takes care of it for you, but if you need to set the pivot to real locations in space, Bake pivot will do that for you.

:::

* `Translation` - the translate X, Y, Z values
* `Rotation` - the rotate X, Y, Z values
* `Scale` - The uniform scale if that is enable, or the scale X, Y Z if disabled.
* `Skew` - the skew (shear) X, Y, Z values, only shown when the object is already skewed
* `Uniform scale` - Toggle the ability to scale uniformly or independantly on each axis

On the left you can move the gizmo pivot, you can see the video below in action.
This is especially useful for the rotation, as it doesn't change anything for translation.

![](/videos/tool_gizmo.mp4)

### ![](/icons/tool_faceGroup.webp) Facegroup {#facegroup}

Facegroups let you organise your object into differently colored faces. You can use these groups in many ways in Nomad:

* A quick selection method for masks
* Hide/show sections of your object
* Organize your object without having to split it into separate parts
* Define uv regions
* Guide the quad remesher
* Additional control for tools like smooth.

#### Facegroup left toolbar {#facegroup-left-toolbar}

* `Group` - The button shows the current facegroup. Tap it to display the available facegroups as patches and pick one. Tap on a patch to rename or change its color, or delete it. `Remove unused` deletes the unused patches, `Reset` removes them all. The plus icon lets you create new patches.
* `Dot` - Paint on the object to define facegroups. When '+ Face Group' is enabled, every new stroke will automatically create a new facegroup, useful for quickly defining regions. A tap will flood fill the selected region. The slider sets the radius of the dot.
* `Relax` - Smooth the borders of facegroups. Very useful for defining clean edges for quad remeshing, or for defining panels for hard surface modelling. The sliders control the radius and intensity of the relax operation.
* Shapes - Create facegroups with shapes instead of a brush, via `Anchor radius`, `Lasso`, `Polygon`, `Line`, `Rect`, `Ellipse` and `Shape`. See [Selection controls](#selection-controls) for more info.
* `Pick` - The sub mode. When enabled, will select the patch where the stroke starts, and apply that patch for the rest of the stroke. Very useful for tidying up facegroup regions; if a facegroup has extended too far, enable `Pick`, start a stroke from where the facegroup patch is correct, and drag up to the border to reassign the correct patch.

#### Facegroup top toolbar {#facegroup-top-toolbar}

A toolbar at the top of the viewport has extra controls:

* `Relax (All)` - Drag to relax the borders of all the facegroups at once.
* `Front` / `Visible` / `Connected` - The same stroke filters as the [Mask](#mask) toolbar.
* `From Normals` - Create facegroups based on the angle between faces. The popup has the `Angle`, and lets you skip small groups based on their `Face count` or `Surface area`, with a `Preview` before you validate.
* `From Parts` - Create a facegroup for each disconnected part.
* `From UVs` - Create a facegroup for each UV island.
* `From Mask` - Create a facegroup from the masked area.
* `On tap` - Choose what a tap on a facegroup does: fill it with the current facegroup, hide it, mask it, or `Pose` it (the tapped group and what lies beyond it get unmasked, and the gizmo lands on the joint, with a `Blur` slider for the mask). A second `On tap` toggle, available when the mesh has a mask, limits the tap to the faces on the same side of the mask.
* `Clear` buttons for the [Hide](#hide) and [Mask](#mask) tools, to unhide everything or clear the mask without leaving the tool.

#### Facegroup settings {#facegroup-settings}

The `Tool` menu extracts facegroups into new objects, with the same options as the [Mask settings](#mask-settings) `Extract`. The `Face Group` button at the top picks which groups are extracted, and there are 2 extra options:

* `Separate` - Create a separate object for each selected face group. When off, the selected face groups stay merged into one object.
* `Gap` - Move each border inward along the surface, a negative value moves it outward to overlap. For neighboring panels, use half the desired gap.

### ![](/icons/tool_hide.webp) Hide {#hide}
Hide or isolate parts of the object. 

The primary modes are controlled from the left hand menu:

* `Dot` - Brush on the object to hide parts of the object.
* Shapes -  Hide with shapes instead of a brush, via `Lasso`, `Polygon`, `Line`, `Rect` and `Ellipse`. See [Selection controls](#selection-controls) for more info.
* `Show` - The sub mode, invert the operation, so the selected mode will show instead of hide parts of the object.

A toolbar will appear at the top of the viewport with extra controls:

* `Clear all` - Restore the objects, all hidden parts will be unhidden. When other objects have hidden parts too, an extra `Clear` button only restores the selected objects.
* `Invert` - Swap the hidden and unhidden parts.
* `Delete` - Delete the hidden part of the object
* `Split` - Split the hidden part of the object into a new shape.
* `Front` / `Visible` / `Connected` - The same stroke filters as the [Mask](#mask) toolbar.
* `On tap` (facegroup) - Use facegroups to quickly hide sections, tapping on a facegroup will hide the entire facegroup.
* `On tap` (mask) - If a mask is active, tapping will hide the masked section.

### ![](/icons/tool_measure.webp) Measure {#measure}
Drag to measure the distance between 2 points. Once placed, you can drag the end points to adjust the measure.

The left toolbar picks how the distance is measured:

* `Line` - A straight line between the two points.
* `Surface` - The distance along the surface, following the cut through the two points as seen from the camera.
* `Cross` - The perimeter of the cross section through the two points, like a tape measure around an arm.
* `Vertex` - Snap the end points to the nearest vertex.
* `Golden ratio` - Show a yellow dot on the golden ratio point of the measure.
* The `?` button shows the volume, surface area and size of the selected objects.

### ![](/icons/tool_arrange.webp) Arrange {#arrange}
Line up and lay out several objects at once, like the align tools of a 2d design app. Select the objects first; with a single object, Arrange works on its separate parts instead. A box is drawn around the selection, drag its handles to scale it.

A toolbar at the top of the viewport has the controls:

* `World` / `Screen` - Arrange along the world axes, or along the screen (left, right, top, bottom).
* `Align` - Align the objects on their minimum, center or maximum, on each axis.
* `Distribute` - Space the objects evenly between the two outer ones, by their minimum, center or maximum. It needs at least 3 objects.
* `Line` - Order the objects in a row along an axis.
* `Grid` - Order the objects in a grid, with a number of objects on `X`, `Y` and `Z`.
* `Circle` - (World only) Order the objects in a circle around the `X`, `Y` or `Z` axis.
* `Sphere` - (World only) Order the objects over a sphere.

`Line`, `Grid`, `Circle` and `Sphere` all have a `Spacing` slider for the gap between the objects.

### ![](/icons/tool_remesh.webp) Quad Remesher {#quad-remesher}

![](/images/tool_quadremesher.webp)

This tool will convert the selected object into a clean quad topology layout, with controls for density, edge flow, symmetry. 

::: tip
Quad Remesher is developed by [Exoside](https://exoside.com/) for iOS and desktop. 

For iOS it is an in-app purchase within Nomad, a one time payment of $16USD.

For desktop, purchase a license from [Exoside](https://exoside.com/quadremesher/quadremesher-buy/). You can purchase it for just Nomad desktop, or a cross license for all supported desktop apps.

If you already own Quad Remesher for another desktop app, you can [purchase an upgrade to all platforms at less cost.](https://exoside.com/quadremesher/quadremesher-upgrade/)

Quad Remesher is not available for Android. Android can use the free open source remeshers of the [Quad Remesh](topology.md#quad-remesh) topology tab (AutoRemesher, Instant Mesh, QuadriFlow), but understand their feature set is more limited.
:::

Until Quad Remesher is unlocked, the top toolbar starts with a cart button instead of the remesh buttons. On iOS it opens the in-app purchase. On desktop it shows `Unlock (purchase, restore, trial)`, which checks your Exoside license (or starts the trial). Once active, the left and top toolbars will be enabled.

* `Dot` - This brush will set the target density. Intensity at 100% will paint in red, which will use twice the target quad density at those regions. Intensity at 0% will paint in cyan, which will use half the target quad density in those regions. Intensity at 50% will paint in gray, which will use the default target quad density.
* `Smooth` - Smooth the red/gray/cyan density transitions.
* `Smudge` - Smudge the density painting.
* `Curve` - Sketch curves on the surface of the sculpt, quad remesher will use these as guides for the edge flow. Tap on a curve to delete it.
* `Path` - Draw paths on the surface of the sculpt, quad remesher will use these as guides for the edge flow. Tap on a path to delete it. 
* `Rect` - Draw rectangles on the surface of the sculpt, quad remesher will use these as guides for the edge flow. Tap on a path to delete it.
* `Ellipse` - Draw ellipses on the surface of the sculpt, quad remesher will use these as guides for the edge flow. Tap on a path to delete it.

#### Quad remesher top toolbar {#quad-remesher-top-toolbar}
![](/images/tool_quadremesher_toolbar.webp)

A toolbar will appear at the top of the viewport with extra controls:


* `<Count>` - Click this to start the quad remesher process, this number tells you what the target quad remesh count will be.
* `Quads` - Set the target quad count by sliding left and right, or tap to set an exact number. Note that this is a guide more than a fixed number, the various controls on the quad remesher will often mean the result will not exactly match this target.
* `Half` - A shortcut to set the target count to half the current poly count.
* `Same` - A shortcut to set the target count to the current poly count.
* `Guides` - toggle to use or ignore the guides. When there are guides, a second `Guides` button shows their number, tap it to delete them all.
* `Density` - toggle to use or ignore density painting. When there is density painting, a second `Density` button removes it.
* `Face Group` - toggle to use or ignore facegroups to steer the quad remesher.
* `Relax` - toggle to automatically relax facegroup borders during quad remeshing. If your have already relaxed/smoothed your facegroup borders, disable this option.
* `Relax Slider` - A shortcut slider to relax the facegroup borders.
* `Hard Edges` - toggle to try and maintain hard edges.
* `Reproject Vertex` - toggle to reproject the new layout to the input mesh.
* `Sym` - Toggle to enable a symmetrical result. Note that symmetry is always calculated around the world x-axis, so ensure your model is at the origin if you expect a symmetrical result.
* `...` - Quadremesher settings popup. 

#### Quad remesher settings menu {#quad-remesher-settings-menu}

The `...` button at the end of the top toolbar opens a popup with the remaining settings:

* `Adaptive Quad Count` - toggle to enable using smaller quads in areas of high curvature, and larger quads in lower curvature.
* `Adaptive Size` - Set the amount of adaptivity. 100% will alow maximum adaptive size, at 0% quads will be uniform.

::: tip

A recipie to get a good quad remesh with minimal artifacts:

* Facegroup the mesh to define your ideal quad flow.
* Facegroup relax to get smooth facegroup borders.
* Decimate. This will ensure you have no thin or distorted faces on the facegroup edge. In the decimate settings ensure facegroup is enabled. This will make triangle edges follow your facegroup edges precisely. 

In the quad remesh options ensure relax is disabled (as you have already relaxed the mesh) and you should get good results.

:::

### ![](/icons/tool_select.webp) Select {#select}
Use the shape modes (`Lasso`, `Rect`, `Ellipse`) to select objects in the scene. `Unselect` will remove objects from the selection.

### ![](/icons/tool_lattice.webp) Lattice {#lattice}
Deform an object with a cage of control points around it, instead of sculpting its surface. Moving a few points of the cage bends, twists or stretches the whole object smoothly, great for adjusting proportions or posing without touching the topology. The deformation stays live until you validate it.

The left toolbar picks how you edit the cage:

* `Points` - Drag the points and edges of the cage directly. Tap a point to select it.
* `View` - Move the camera without editing the cage.
* `Relax` - A brush that relaxes the cage points under it.
* `Elastic` - A brush that pulls the cage points with an elastic falloff, like the [Elastic](#elastic) tool.
* `Gizmo` - Move, rotate and scale the selected points with the gizmo. Its sub mode is `Pivot`.
* `Lasso` - Select cage points with a lasso, `Unselect` removes them from the selection.

The shape popup also has `Soft radius`, which lets point drags move the neighboring points too (in grid cells, 0 moves only the selection), and `Invert selection`.

A toolbar at the top of the viewport has:

* `Validate` - Apply the deformation to the object and remove the cage.
* `Reset` - Remove the cage and its deformation.
* `Opacity` - The display opacity of the cage.
* `Occluded` - The display opacity of the parts of the cage that are behind the object.
* `Mirror side` - With symmetry, cycle which mirror side of the cage is shown and can be picked, with its own `Opacity` for the hidden side.
* `Grid points` - Which points of the cage can be moved: the full grid, the surface and the center point, or the surface only.
* `Rigidity` - How stiff the deformation is, from smooth (0%) to rigid and linear (100%).
* `Falloff` - How far the deformation fades outside the cage.
* `Align` - Align the cage with the object, or with the world.
* `X`, `Y`, `Z` `Division` - The number of cells of the cage on each axis. The mode button next to them sets how they relate: `x = y = z` uses the same count on the 3 axes, `Uniform` keeps the same spacing between the points on every axis, and `Custom` lets you set each axis freely.

#### Lattice settings {#lattice-settings}
* `Roll speed` - The same roll options as the [Move](#move-settings) tool, used when dragging cage points.

### ![](/icons/tool_bend.webp) Bend {#bend}
Bend an object along a curve. The object stretches between the 2 ends of the curve, and follows it as you move its points. Great for tails, tentacles, horns, or to curve a straight ornament. It works on primitives too, and the bend stays live until you validate it.

A typical bend goes like this:

* Select an object and pick the Bend tool. A curve appears along the object.
* With `Activate` off, place the curve where it fits the object. The object doesn't move yet.
* Turn `Activate` on, then move the points of the curve to bend the object.
* `Validate` when you like the result.

#### Bend toolbar {#bend-toolbar}

* `Activate` - Bend the object with the curve. While off, the curve moves without bending the object, so you can place it first.
* `Snap` - Snap the curve onto other objects, with the same `Snap` and `Conform` options as the [Tube](#tube-top-toolbar).
* `Curve type` - How the curve goes through its points, see [curve types](stroke.md#bezier).

While `Activate` is off:

* `Reset` - Put the curve back to its default place.
* `Auto fit` - Lay the curve along the middle of the object.
* `Surface fit` - Lay the curve along the object, following its surface.
* `Medial` - The points you drag land in the middle of the object under the pointer, instead of on its surface.

While `Activate` is on:

* `Validate` - Apply the bend to the object and remove the curve.
* `Reset` - Remove the bend.
* ![](/icons/eye_open.webp) - Show or hide the bend, to compare with the original.
* `Flip curve` - Swap the 2 ends of the curve. It doesn't change the shape.
* `Radius` - Scale the object along the curve: one value for the whole curve, one for each end, or one per point.
* `Rotate` - Twist the object along the curve, with the same choices.
* `Smoothness` - How smoothly the shape follows the curve. Lower values follow each slice tightly for sharper tapers and pinches, higher values blend more softly.

The last 2 buttons don't show for primitives:

* `Mask` - The masked parts don't bend.
* `Hide` - The hidden parts don't bend.

### ![](/icons/tool_conform.webp) Conform {#conform}
Drag an object against others and it wraps around them, instead of going through them. Use it to fit clothes, straps, armor or a bandage on a character. It works on planes and other open surfaces too. When a [layer](layers.md#layers) is selected, the result goes into that layer.

The left toolbar picks how you move the object:

* `Transform` - Drag the object directly, like the [Transform](#transform) tool. The handle around it has a round dot to rotate, and a square one to scale.
* `Elastic` - Pull a part of the object with an elastic falloff, like the [Elastic](#elastic) tool.
* `Gizmo` - Move, rotate and scale the object with the gizmo.
* `Falloff` - The gizmo again, but its effect fades with the distance.

#### Conform toolbar {#conform-toolbar}

* `Validate` - Finish, and keep the current shape.
* `Snap` - (`Transform` only) The object follows the surface under your finger, and turns with it.
* `Wrap` - Pull the mesh onto the nearby surfaces. Tap again to pull closer.
* `Attract` - Pull the nearby parts of the mesh toward other surfaces while you drag. At 0%, the mesh only collides, without sticking.
* `Rigidity` - How much the object resists the deformation. Raise it for hard parts like armor, lower it for cloth.
* `Detail` - How finely the object can deform. Higher values follow smaller shapes, but are slower.
* `Self collide` - Stop the object from going through itself.
* `Mask` - The masked parts don't deform.
* `Hide` - The hidden parts are ignored.

::: tip
The settings apply to your next drag. If the object doesn't wrap tightly enough, raise `Attract` and `Detail`, lower `Rigidity`, then drag again or tap `Wrap`.
:::

### ![](/icons/tool_view.webp) View {#view}
This "tool" does nothing in particular, this is simply a way to view the model without modifying your scene.

#### View settings {#view-settings}
While the View tool is active, these settings override some display options, so you can get a clean view for presenting or checking your model:

* `Primitive (Edit)`, `Repeater (Edit)`, `Light (Edit)`, `Camera (Edit)` - Allow editing primitives, repeaters, lights and cameras in the viewport while in the View tool. Disable them to avoid moving their handles by accident.
* `Camera shortcut (always)` - Always display the camera shortcut buttons on the viewport.
* `Show mask`, `Outline`, `Darken unselected objects` - Show the mask, the outline of the selected objects, or darken the unselected objects. `Auto` follows your usual setting, `No` and `Yes` force it.
* `Show line (Symmetry)`, `Show plane (Symmetry)` - Show the symmetry line or plane, with the same `Auto`, `No` and `Yes` choices.
* `Icon` - Show the icons of groups, repeaters, lights, cameras and the hierarchy in the viewport, with the same choices.


## Toolbox context menu {#toolbox-context-menu}

![](/images/tools_context_menu.webp)

A right click or long press on a tool in the toolbox will bring up a context menu. This menu has the following options:

* `Save` - save any changes you made to the tool
* `Clone` - duplicate the tool into a new tool shortcut
* `Last save` - revert to the previously saved version of the tool
* `Icon` - change the icon for the tool. When the tool has a custom icon, this button removes it.
* `→ ...` - move the tool into another folder of the toolbox, or a new one
* `Reset` - reset the tool to its defaults

Cloned tools also have `Rename` and `Delete`.