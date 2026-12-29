# Surface Slide for Cinema 4D 1.1.0

![Surface Slide for Cinema 4D](assets/surface-slide-cover.png)

**Cinema 4D 2027 · Windows x64**

[Download Surface Slide 1.1.0](https://github.com/VitalSkib/Surface-Slide-C4D-Plugin/releases/download/v1.1.0/Surface-Slide-1.1.0-Windows-x64.zip) · [Release notes and checksums](https://github.com/VitalSkib/Surface-Slide-C4D-Plugin/releases/tag/v1.1.0)

Slide points, edges and polygons across the original surface of the mesh you’re editing. Keep using **Move** or **Polygon Pen**. Hold **M** or **Semicolon (`;`)** while dragging. Surface Slide keeps a reference in memory without adding a duplicate, tag or deformer to your scene.

The workflow is inspired by [Maya’s Move Tool constraints](https://help.autodesk.com/cloudhelp/2027/ENU/Maya-Basics/files/GUID-9BCE8B23-6DA6-4C7F-B897-7E25D6E8A865.htm). Cinema 4D has a dedicated [Slide tool](https://help.maxon.net/c4d/2027/en-us/Content/html/XSLIDETOOL.html). Surface Slide gives you both surface projection modes and automatic edge following during a regular drag.

## What’s new in 1.1.0

- Open **Extensions → Surface Slide Settings** to edit settings in the Attribute Manager while keeping your current tool active.
- See the actual percentage traveled along an edge, a midpoint marker and an optional snap at 50%.
- Choose a percentage step for Move and Polygon Pen. Keep it active or hold Shift when you need it.

## Installation

1. Download the **Windows x64 ZIP** above. GitHub’s automatic source archives contain the public documentation and artwork only.
2. Close Cinema 4D. When upgrading, save your existing `SurfaceSlide.ini` or `SurfaceSlideNative.ini`. Move older plugin copies outside all plugin search paths.
3. Extract the included `SurfaceSlide` folder into the `plugins` directory of your Cinema 4D preferences folder. Place your saved INI next to `SurfaceSlide.xdl64`. On startup the plugin copies the legacy settings to `SurfaceSlide.ini` only if the new file is missing.
4. Restart Cinema 4D. Open **Surface Slide Settings** from Extensions or search for it with **Shift+C**. Changes are saved automatically. The plugin folder must be writable to save settings.

## Which key should I hold?

Select an editable polygon object and enter point, edge or polygon mode. Drag an existing component. Preselection is optional. Release the mouse before releasing the key.

| Key | What happens | When to use it |
| --- | --- | --- |
| **M** · Along Normals | Each point projects back along its starting normal. If there’s no suitable intersection, it stays at its last accepted position. | Small, directed edits where you want to keep the direction of travel predictable. |
| **Semicolon (`;`)** · Closest Point | Each point moves to the nearest surface position found on neighboring faces. | Moving around a bend where the original normal stops intersecting the surface. |
| Both keys or neither | Pauses the surface constraint. | Free movement during the drag. |
| **Ctrl+Alt+M** between drags | Replaces the stored reference with the current mesh. | After reshaping the mesh or starting a new series of edits. |

**Why do the modes sometimes look identical?** Both follow the same orange guide during Edge Slide. The results also tend to match on flat surfaces. To compare them, turn off **Auto Edge Slide** and drag a point toward the silhouette of a sphere. Undo and repeat with the other key.

The default bindings follow physical key positions. Semicolon is immediately to the right of L on a US keyboard. Custom shortcuts can conflict.

## Edge Slide and settings

With either mode key held, drag a point toward a connected neighbor, or drag one edge toward the opposite side of a quad. The orange guide shows the captured path. Turn away from it to resume surface projection.

| Setting | Effect |
| --- | --- |
| **Auto Edge Slide** | Captures an aligned edge automatically. Turn it off to stay on the surface without edge constraints. |
| **Snap to midpoint (50%)** | Catches the green midpoint during continuous edge sliding. Quantized steps take priority. |
| **Edge highlight and percentage** | Shows the guide and accepted slide percentage. **FACE LIMIT** means the next position would collapse or flip a face. |
| **Reference mesh** | Shows the stored surface in cyan and accepted point positions in green. |
| **Quantize** | On by default. When enabled, every edge slide uses the chosen step. When disabled, hold **Shift** after starting the slide for temporary steps. |
| **Step** | Percentage of each guide, from 0.1% to 100%. The default is **5%**. This setting is independent of Cinema 4D’s Move and Scale increments. |

**0%** is the start of the current drag. **50%** is halfway to the neighbor. Both ends of an edge travel the same fraction of their own guides. For guides of 20 cm and 100 cm, a 50% slide moves the endpoints 10 cm and 50 cm. Travel stops short of the far endpoint to avoid merging vertices.

## Reference and limits

- The reference persists across point edits and Undo. It stays in memory for the current series of edits and is never saved in the scene. Changing the object, transform or topology can rebuild it.
- Guides use the mesh at the start of each drag. They can diverge from an older reference. Reset with **Ctrl+Alt+M** when you want to adopt the new shape.
- Polygon Pen keeps its own Auto Weld and Reproject Result settings. Topology changes end the constraint.
- Projection moves vertices. Faces, silhouette and volume can still change. The reference uses the editable base mesh before subdivision or deformation.
- The automatic edge constraint supports one point or one edge on a quad. Dense meshes, symmetry and soft selection have limited testing.

## Compatibility and license

Cinema 4D 2027 on Windows x64 with the Microsoft Visual C++ runtime. The plugin is unsigned. Check the ZIP against `SHA256SUMS.txt` on the release page.

Free for personal and commercial use. Source code is closed. Redistribution, modification, resale and repackaging require prior permission from the copyright holder. Provided as is, without warranty.
