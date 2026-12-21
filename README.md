# Surface Slide 1.0.0

![Surface Slide for Cinema 4D](assets/surface-slide-cover.png)

[Download 1.0.0 for Windows x64](https://github.com/VitalSkib/Surface-Slide-C4D-Plugin/releases/tag/v1.0.0)

In Autodesk Maya, the [Move Tool’s Transform Constraint](https://help.autodesk.com/cloudhelp/2027/ENU/Maya-Basics/files/GUID-9BCE8B23-6DA6-4C7F-B897-7E25D6E8A865.htm) lets you slide vertices and edges across the active mesh (**Surface**) or along its edges (**Edge**). When sliding across a surface, **Along Normals** projects each vertex back onto the mesh along its normal. **Closest Point** places it at the nearest point on the surface.

Cinema 4D has a separate [Slide tool](https://help.maxon.net/c4d/2026/en-us/Content/html/XSLIDETOOL.html). Polygon Pen’s [Reproject Result](https://help.maxon.net/c4d/en-us/Content/html/TOOLPOLYPEN-MDATA_MAINGROUP.html) projects components onto a target surface behind them in the current view, typically a separate mesh used for retopology. It does not keep a copy of the mesh’s pre-edit shape as a projection target. Neither [Move](https://help.maxon.net/c4d/en-us/Content/html/TOOLMOVE.html) nor Polygon Pen offers the same choice of projection modes on the mesh’s original surface.

**Surface Slide** brings that workflow to Cinema 4D’s **Move** and **Polygon Pen**. Hold **M** for Along Normals or **;** for Closest Point while dragging a point, edge or polygon. The plugin stores the original surface of the mesh you’re editing in memory. You can slide several edges across that same surface without creating a second mesh or switching tools.

## Installation

1. Download `Surface-Slide-1.0.0-Windows-x64.zip` from the release page. GitHub’s source archives contain the documentation only.
2. Close Cinema 4D. Move any older Surface Slide folder outside all plugin directories.
3. Extract the `SurfaceSlideNative2027` folder into the `plugins` directory of your Cinema 4D preferences folder. Restart Cinema 4D.

The folder contains one compiled plugin. No extra scene objects, tags or deformers are needed. The plugin loads silently and has no separate tool to select.

## Controls

Make a polygon object editable, switch to point, edge or polygon mode, then drag with **Move** or **Polygon Pen**. Preselection is optional. You can press the key after starting a drag.

| Physical key | Effect |
| --- | --- |
| **M** | **Along Normals** projects along the starting normal. Useful for small, directed adjustments. |
| **;** (right of **L**) | **Closest Point** follows the nearest reachable area of the reference. Try this on stronger bends. |
| Both keys, or neither | Pause the constraint during the drag. |
| **Ctrl+Alt+M** with the mouse released | Use the current mesh as the new reference. |

The plugin reserves these unmodified keys in supported editing contexts. Custom shortcuts can conflict. Release the mouse before releasing the mode key to finish a constrained move.

## Automatic Edge Slide

With either key held, drag one point along a neighboring edge or one edge toward the opposite side of a quad. The orange guides show the path. Both ends of a moving edge travel the same fraction along their respective guides. Move the cursor sideways to return to surface projection.

Edge Slide skips ambiguous directions and very short screen projections. A triangle cannot provide a pair of guides for an edge. Loops and groups use surface projection. Rotate and Scale also use surface projection only.

To disable automatic snapping, create `SurfaceSlideNative.ini` beside the plugin with the following contents and restart Cinema 4D. If the file already exists, edit the corresponding setting.

```ini
[SurfaceSlide]
auto_edge_slide=0
```

## Reference and limits

- The cyan guide shows the base polygon mesh stored in memory for the current series of edits. The green markers show accepted positions. The guide can remain visible after mouse release while a mode key is held.
- Point edits and Undo do not reset the reference. Use **Ctrl+Alt+M** after reshaping the mesh. A change of object, transform or topology can rebuild the reference on the next drag. The reference is not saved in the scene.
- Orange guides follow the current mesh at the start of each drag. They may diverge from an older cyan reference. Switching back to surface projection can then shift a point.
- Polygon Pen can move existing components. Changes to topology end the constraint. Auto Weld and Reproject Result keep their native settings.
- Projection constrains vertices. Faces, silhouette and volume can still change. A move may stop near a boundary or before a face collapses or flips.

## Compatibility

Cinema 4D 2027 on Windows x64. Uses the Microsoft Visual C++ runtime. The reference is the editable base mesh, before subdivision or deformation. Performance on dense meshes and support for symmetry and soft selection are unverified.

## License

Free for personal and commercial use. Source code is closed. Redistribution, modification, resale and repackaging require prior permission from the copyright holder. Provided as is, without warranty.
