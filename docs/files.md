# ![](/icons/open.webp) Files {#files}

The files menu allows you to save and load nomad projects, import and export 3d models, export rendered images, and link Nomad with other apps. It has four tabs: `Files`, `Render`, `Turntable` and `Link`.

![](/images/file_menu.webp)

## Current project {#project}
![](/images/file_project.webp)

The thumbnail at the top shows the current project, with the size of its file, auto save and saved history next to it. Tap the thumbnail to bring up a mini browser of your projects, then tap a project to get a menu to open, add, overwrite, clone, rename or delete it.

When the project has changes that aren't saved yet, `Unsaved changes!` is shown under the thumbnail.

### New projects {#scope}
On desktop and iOS, choose where your new projects are saved. Nomad also asks the first time you save, and you can change it here later:
* `Nomad` - Projects are saved in the Nomad folder and listed in the Files menu.
* `Computer` - (Desktop) It works like most desktop apps: `Save` opens the file explorer, and a project opened from your computer saves back to the same file.
* `Files app` - (iOS) `Save` asks where to put a new project, in iCloud Drive or OneDrive for example. A project opened from the Files app saves back to the same file.

With the last 2, tapping the thumbnail shows your `Recent files` instead of the project browser. A button in the list switches between these files and the projects inside Nomad.

### ![](/icons/nomad.webp) Preset {#preset}
Access a collection of demos and character components. Select one, then select again to choose to `Open` it or `Add to scene`. You can also download free models from Poly Haven from this browser.

![](/images/file_preset_preview.webp)

### ![](/icons/history.webp) History... {#history}
Quick access to the history options of the project, such as `Save history`, which keeps your undo history when the project is saved. A green badge on the button shows that the history is saved with the project. See [History](history.md#save-history) for details.

### ![](/icons/save.webp) Save {#save}
Save the Nomad project. If the project has never been saved, you'll be asked for a name.

### ![](/icons/save_as.webp) Save As... {#save-as}
Save the project under a new name, as a new project.

### ![](/icons/save_as.webp) Overwrite... {#overwrite}
Display the project browser to save the current scene over another project. Enable `Only include selected objects` to save just the selected objects instead of the whole scene. The browser also has a `Save As...` button to save as a new project instead.

### ![](/icons/pencil.webp) Rename {#rename}
Display a text box to rename the current project.

### ![](/icons/open.webp) Open... {#open}
Display the project browser to open a project.

### ![](/icons/add_file.webp) Add to scene... {#add}
Display the project browser, when a project is selected its contents will be merged with the current scene.

### ![](/icons/trash.webp) Delete... {#delete}
Display the project browser, any selected projects will be deleted from the file system.

### ![](/icons/new_file.webp) New {#new}
Start a new project, if there are unsaved changes you will be asked to confirm. The confirmation also has:

* `Template` - What the new scene starts from. Tap the thumbnail to pick `Nomad`, the default scene, or one of your own templates. Tap a template of yours again to rename or delete it.
* `Save as template` - Turn the current scene into a template. New scenes start from a copy of it: objects, lights, camera, background and post process.
* `Save history` - Whether the new project keeps its undo history when you save it.

::: tip
If you always start by adding the same base mesh, lights or background, set up a scene once and save it as a template.
:::

### ![](/icons/autosave.webp) Auto Save... {#auto-save}
Menu to control auto save options. Enable `Auto Save` to save your project in a separate file at regular intervals. The badge on the button shows whether it's on.

The reason why Nomad doesn't save in background is because 3d files can be pretty big so it can induce a significant lag while you are sculpting.

Additionally, to avoid out-of-memory issues the scene is typically compressed before the saving operation.
This compression/decompression will slow down the save operation as well.

### Save interval {#timer-pop-up}
How many minutes Nomad waits between auto saves.

### Show countdown {#popup-timeout}
Show a countdown before each auto save, so you can cancel it if you're in the middle of something. When disabled, Nomad saves as soon as you stop sculpting.

### ![](/icons/trash.webp) Discard Auto Save {#discard-autosave}
If an auto save file exists for a project, it will automatically be loaded instead of the original project. If this isn't required, this button will delete the autosave. Loading the file will then load the last manual save of the project.

### ![](/icons/open.webp) Open outdated save {#open-outdated-save}
When a project has both an auto save and a manual save, this button opens the older of the two (`Open outdated auto save` or `Open outdated manual save`), with its date. Handy if the latest save isn't the one you wanted.

### ![](/icons/storage.webp) Recently deleted... {#recently-deleted}
Nomad keeps the data of projects that left the projects folder, and files replaced by an import, for 30 days before deleting them for good. Files that failed to import stay until you delete them. This list shows them with their size and date.

Tap a file to import it again, or to load its preview if it has none. `Load all previews` does it for the whole list. On desktop, `Explore` shows the file in your file browser. You can delete the files one by one or with `Delete all`.

## Import {#import}

### ![](/icons/add_file.webp) Import {#import-button}
For importing 3d files that aren't Nomad projects.

When you import an external scene file to Nomad, you can either *add* it or start a *new* project with it.

Adding a file will simply add the objects into the current scene.
Choosing `New` will create a new Nomad project with the new objects in it.

The import window lists every file you picked, with its own import options. Images can also be imported this way: choose for each one whether it becomes an `HDRI`, a `MatCap`, a `Reference`, an `Alpha`, `Textures` or a `VDM`.

Nomad can import these formats:
- Nomad (.nom)
- glTF (.glb, .gltf)
- OBJ (.obj)
- STL (.stl)
- 3MF (.3mf)
- PLY (.ply)
- FBX (.fbx)
- ZBrush (.ztl, .zpr, .zbp)
- USD (.usd, .usdz, .usda, .usdc), on platforms that support it
- SVG (.svg), as a [Shape](scene.md#shape)

ZBrush materials (.zmt) are imported as `MatCap`, and the alphas and VDM of ZBrush brushes (.zbp) can go to your brush libraries. The help button next to the `Import` title lists all the formats.

### ![](/icons/cog.webp) Settings {#advanced}
The `Settings...` button next to the project thumbnail shows the main import options. These settings are not saved, and the import window shows the options that apply to the files you're importing.

### All formats {#project-gltf-obj-stl-fbx}
#### ![](/icons/nomad.webp) Keep topology {#keep-topology}
Nomad by default will attempt to fix problem geometry on load. Enabling this will stop Nomad from vertex/face reordering, merging duplicates, and removing unused vertices.

::: warning
With `Keep topology`, operations such as Boolean, Join, Decimate or Manifold might not merge duplicate vertices.
:::

#### ![](/icons/image.webp) Skip textures {#skip-textures}
Do not load the textures embedded in the file, for formats that support it like glTF.

### Nomad / glTF {#project-gltf}
#### ![](/icons/sliders.webp) Load UI settings {#keep-gui-settings}
When opening or importing a project file, load all the interface settings that were saved in it.

### OBJ {#obj}
#### ![](/icons/group_gray.webp) Split OBJ by groups {#split-obj-by-groups}
Enable splitting OBJ groups into separate objects.

#### ![](/icons/vertex.webp) Merge duplicate positions {#merge-duplicate-positions}
Merge vertices that share the same position.

#### ![](/icons/uv.webp) Merge duplicate UVs {#merge-duplicate-uvs}
Merge texture coordinates that share the same UV.

#### ![](/icons/paint.webp) Color Space {#color-space}
Set the color mode interpreted from the file as `Auto`, `Linear`, or `sRGB`. Try to toggle this option if the colors seem incorrect.

#### ![](/icons/image.webp) Format {#normal-format}
The normal map format of the textures: `Auto`, `OpenGL (+Y)` or `DirectX (-Y)`. Try the other one if the details of the normal map look inverted.

### PLY / STL {#ply}
#### ![](/icons/paint.webp) Color Space {#color-space-ply}
Set the color mode interpreted from the file as `Auto`, `Linear`, or `sRGB`.


### FBX {#fbx}
#### ![](/icons/uv.webp) Merge duplicate UVs {#merge-duplicate-uvs-fbx}
Merge texture coordinates that share the same UV.

#### ![](/icons/paint.webp) Color Space {#color-space-fbx}
Set the color mode interpreted from the file as `Auto`, `Linear`, or `sRGB`.

#### ![](/icons/image.webp) Format {#normal-format-fbx}
The normal map format of the textures: `Auto`, `OpenGL (+Y)` or `DirectX (-Y)`.

### ZBrush {#zbrush}
#### Dynamic subdivision {#zbrush-dynamic-subdivision}
Turn ZBrush's Dynamic Subdivision into [multiresolution](topology.md#multiresolution) levels. Disable it to only import the low-poly meshes and save memory.

### USD {#usd}
#### ![](/icons/paint.webp) Color Space {#color-space-usd}
Set the color mode interpreted from the file as `Auto`, `Linear`, or `sRGB`.

#### ![](/icons/image.webp) Format {#normal-format-usd}
The normal map format of the textures: `Auto`, `OpenGL (+Y)` or `DirectX (-Y)`.



## Export {#export}
Save to a 3d geometry format that can be used in other software. 

![](/images/file_export.webp)

Different file formats support different features, the options available will change based on the selected file type.

<!-- https://www.tablesgenerator.com/markdown_tables# -->
<!-- http://markdowntable.com/ -->
|                                 | NOM    | GLTF/GLB             | OBJ  | USD | PLY  | STL   | FBX                    |
| :-----------------------------: | :----: | :------------------: | :--: | :--: | :--: | :---: | :--------------------: |
| [Vertex Colors](#vertex-colors) | ✅     | ✅                   | ✅   | ✅ | ✅    | ✅    | ✅                     |
| [Vertex PBR](#pbr-paint)        | ✅     | Nomad ✅<br>Other ⚠️ | ❌   | ✅ | ✅    | ❌    | ❌                     |
| Quad                            | ✅     | Nomad ✅<br>Other ⚠️ | ✅   | ✅ | ✅    | ❌    | ✅                     |
| [Layers](#layers)               | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Objects                         | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Face Group                      | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Hierarchy                       | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Lights                          | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Textures                        | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Primitives, Postprocess, etc    | ✅     | Nomad ✅<br>Other ❌ | ❌   | ❌ | ❌    | ❌    | ❌                     |


### ![](/icons/export.webp) Export button {#export-button}
Click this to export the geometry using the selected settings. The button shows the selected format and an estimate of the file size. On Android, a `Share` button next to it sends the file straight to another app.

### File format {#file-format}
Pick the format to export: `NOMAD`, `glTF`, `OBJ`, `FBX`, `PLY`, `STL`, `3MF` or `USD`. NOMAD is Nomad's own format, it won't load in other software, so it's mostly for re-importing into Nomad.

### Include {#allvisibleselected}
Choose which objects will be exported: `All`, `Visible` or `Selected`. The number next to each option shows how many objects will be exported.

### One file per object {#one-file-per-object}
Export each object in its own file. The number shows how many files will be written.

### Type {#type}
When the export writes several files (one file per object, or OBJ with textures), save them in a `Folder` or a `Zip`. Some apps (Google Drive, One Drive, etc) don't support folder import, so you can use Zip instead.

### Embed history {#embed-history}
NOMAD only. Include the undo history inside the file, it will be restored when the file is opened in Nomad. It increases the file size, and needs the whole scene to be exported as a single file.

### Embed assets {#embed-assets}
NOMAD only. Include your custom matcaps, environments, and fonts in the file. Built-in assets are not embedded.

### Vertex colors {#vertex-colors}
Export vertex colors if supported by the file format. Some 3d software can read them, but not all.

For OBJ you can choose:
* `None` - No colors.
* `RGB` - Colors are appended after the vertices.
* `MRGB (ZBrush)` - An alternative way to encode color, which also supports mask data.

### Color Space {#color-space-export}
OBJ only, with `RGB` vertex colors. Write the colors as `Linear` or `sRGB`.

### PBR paint {#pbr-paint}
Export roughness, metalness and mask painting. Other software may ignore this data.
PBR vertex colors are exported as secondary vertex colors attributes.
The channels are packed in the following way:

|           | Channel  |
| :-------: | :------: |
| Roughness | R        |
| Metalness | G        |
| Masking   | B        |


### Layers {#layers}
Layers are supported through glTF morph targets. This is officially supported by glTF, so it should work in other software as well.
Nomad also exports per-layer colors, roughness and metalness but it will be ignored by other software.

### Layer painting {#layer-painting}
Export layer painting, usually ignored by other software.

### Face Group {#face-group}
Export facegroups, exporting can sometimes interfere with other software.

### Write Objects {#write-objects}
OBJ only. Keep objects separated. Disable it to export everything as a single object, for example to use the Substance Painter 'Mesh ID / Polygroup' feature.

### Normals {#normals}
Export normal information. Note that Nomad will always compute its own normals when importing other file formats.

### Tangents {#tangents}
Export tangent information, used if the model has normal maps. 

### Textures {#textures}
If textures have been added to the material, they will be exported. Note that this will not bake textures, that is done via the bake options in topology.

### Format {#fbx-format}
FBX only. `Binary` is smaller but might not work in every application, `Ascii` is a text file.

### Compressed {#compressed}
FBX only. Reduces file size at the cost of slower export and import.

### 3MF {#3mf}
3MF is the format to pick for 3d printing. Unlike STL, slicers read the real size and the colors of your model. Layers are lost.

* `Unit` - The real size of one Nomad unit: millimeters, centimeters, meters or inches. Slicers use it to scale the model.
* `Colors` - What to do with the vertex colors:
    * `None` - No colors.
    * `Vertex` - Keep the painting as it is. Bambu Studio reads it and picks the filaments itself.
    * `Filaments` - Reduce the painting to a few flat colors, for OrcaSlicer, PrusaSlicer and Bambu Studio. `Count` sets how many colors to keep at most, and the most used color becomes filament 1.
* `Join all` - Everything becomes a single object. The slicer then keeps the parts in place, instead of dropping each one on the bed.

::: tip
With `Filaments`, paint with flat colors and hard edges: soft edges and gradients between 2 colors don't get a color of their own.
:::

### Preset {#usd-preset}
USD only. Pick the app you're exporting for: `OpenUSD`, `Apple`, `Procreate` or `Zbrush`. Some options are only available for some presets.

### Instance {#instance}
USD only. Export instanced objects as instances, instead of duplicating their geometry.

### Allow skew {#allow-skew}
USD only. Allow skew in the matrix transforms. When disabled, Nomad splits skewed transforms into separate scaling and rotating transforms.

### Repeater {#repeater}
USD only. Export the copies made by repeaters as instances.

### Join copies {#join-copies}
Each object and its repeater copies become a single object.

::: tip Tip: Import roughness and metalness to Blender

Blender can import glTF/glb, but doesn't automatically understand vertex attributes for metalness and roughness. To use them, in the material editor create a Vertex Color node, set its property to the next color attribute (usually Col.001). Connect a 'Separate XYZ' node, send X to roughness, and Y to Metallic.

This video shows the process:

![](/videos/blender_pbr.mp4)

::: 

::: tip Tip: USD feature support

USD is a complex format, it's specification supports many features, but not all 3d software will support them. OSX/iOS don't support vertex color for example.  The preset modes within the USD exporter attempt a best guess at  compatibility with OpenUSD, Apple, Procreate, Zbrush.

::: 

## ![](/icons/screen.webp) Render {#render}

Export an image that is the combination of all the settings in the project (lights, materials, post processing etc). 

![](/images/file_render.webp)
### ![](/icons/preview.webp) Preview {#preview}

The `Preview` button next to the menu title makes the interface see-through, to help preview the framing of the final result.

### ![](/icons/home.webp) Focus {#focus}
Frame the scene or the selection so it fits the render size. Tap again to switch between the two.

### ![](/icons/map.webp) Heightmap {#heightmap}
Render the scene as a grayscale height map seen from the camera, the closest parts being the brightest. Enabling it switches to the square `1∶1` ratio and frames the selection. A small bar in the viewport lets you adjust the `Focus` of the gradient.

When `Heightmap` is on, a `Save as alpha` button appears next to the export button, to save the render as a new brush alpha instead of exporting a file.

### ![](/icons/opacity.webp) Transparent background {#transparent-background}
Enable an alpha channel for the render, useful to combine the render with other images in 2d programs. Note that partial transparency is not supported.

### ![](/icons/sliders.webp) Show interface {#show-interface}
Enable including Nomad's UI in the render.

### Ratio {#final-size}
The shape of the image: the ratio of your screen, `1∶1`, `4∶3`, `3∶2`, `16∶9`, or custom (`x∶x`). The button next to them swaps the width and the height, to go from landscape to portrait.

While the menu is open, a frame is drawn in the viewport to show what will be rendered, if it doesn't match the screen.

### Resolution {#render-resolution}
The size of the long side of the image, in pixels, up to 8192. The button next to the slider lists common sizes for the ratio you picked.

### Width / Height {#render-ratio}
With the custom ratio, set the width and height of the image. You can also crop directly in the viewport: drag the corners and sides of the frame to resize it, and its center knob to move it.

### ![](/icons/export.webp) Export → PNG {#export-png}
Click this button to start the render process, it shows the size of the image. When complete you can then choose how to save or share it. Very large sizes ask for a confirmation first, and Nomad warns you when the size may not fit in the memory left on your device: save your project before, in case your device runs out of memory.

## ![](/icons/turntable.webp) Turntable {#turntable}

Export an animation of the camera turning around your scene, ready to share.

* `Export` - Start the export. The button shows the format and the size.
* `Format` - `MP4` for a video, or `GIF` for an animated image. MP4 looks much better, GIF is limited to a few colors.
* `Resolution` - The size of the long side, in pixels. The button next to the slider lists common sizes.
* `Transparent background` - GIF only. A pixel is either transparent or opaque, so the edges can look jagged.
* `Duration` - How long a full turn takes, from 1 to 4 seconds.
* `Max frame sampling` - Many of Nomad's high quality rendering effects come from combining several frames together. This slider sets how many frames to combine, and its checkbox turns it on or off. Higher values look better but take longer to export.
* `Rotation pivot` - What the camera rotates around: `Keep current` keeps the current pivot, `(0, 0, 0)` uses the center of the world, `Scene` the center of the scene.

## ![](/icons/network.webp) Link {#link}

Connect Nomad with another device or app, to send and receive objects, or to sync your edits live. One device hosts the session, the others join it.

### Enable GoZ {#enable-goz}
Desktop only. Exchange meshes with ZBrush on this computer. `Send` imports them into ZBrush, `Get` imports from the running ZBrush: `Selection` takes the active subtool, `Scene` takes all subtools. You can also press GoZ in ZBrush at any time.

### Mode {#link-mode}
* `Off` - No link.
* `Host` - This device hosts the session and waits for others to join.
* `Join` - Search the nearby devices, then tap the host's name to join it.

To link two Nomad, pick `Host` on one device and `Join` on the others. To link with Blender, Nomad should be the host: the help button next to the `Link` title shows how to install the Nomad Blender Link extension.

### Paired devices {#paired-devices}
The key button lists the devices and apps that you accepted. Remove one from the list and Nomad will ask again the next time it connects.

### Allow AI apps {#allow-ai-apps}
Desktop only. Let AI apps on this computer control Nomad through MCP, a protocol that many AI assistants support. No sign-in or key is needed, but Nomad asks you once before an app takes control.

* `MCP` - Copy the address, then add it to your AI app as an HTTP MCP server.
* `Copy setup prompt` - Copy a message that you can send to your AI app, so it sets up the connection itself.

### ![](/icons/network.webp) Network port {#network-port}
The network port used by the link. Change it only if another app already uses it.

### Send / Get {#send-get}
Once connected, `Send` your `Selection` or the whole `Scene` to the other device, or `Get` them from it. `Replace` deletes the current scene, then gets the other device's scene.

### ![](/icons/link.webp) Live sync {#live-sync}
Stream your edits to the other device as you work. `Working view` also syncs the camera. `Edits` sets which device sends the edits: `Auto` gives the direction to the latest activity. Then choose what is synced: `Objects & geometry`, `Materials`, `Lights`, `Cameras`, and when the other side supports it, `Shading` and `PostProcess`.

::: tip
Existing objects need one `Send` or `Get` first, to link them before live sync can update them.
:::
