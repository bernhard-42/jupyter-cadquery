# Changelog

## Release v5.4.0 (01.12.2026)

- **Viewer changes**

    - **Changes**
        - `jupyter_cadquery` depends on `cad-viewer-widget>=4.4.0, <4.5` (was `>=4.3.0, <4.4`) and `ocp-viewer-core>=1.3.0, <1.4.0` (was `>=1.2.0, <1.3.0`), so it installs beside OCP CAD Viewer 4.4.0 and ocp_viewer 1.4.0; cad-viewer-widget 4.4 ships ocp-viewer-core JavaScript 1.3.0, whose major.minor the Python side has to match

- **Inherited changes**
    - **from ocp-viewer-core 1.3.0** (was 1.2.0)
        - `edge_ids`, `face_ids` and `vertex_ids` in `ocp_viewer_core.selectors`: the viewer's indices of given build123d or CadQuery shapes, the inverse of `select_edges`, `select_faces` and `select_vertices`
        - The MCP server for agents works with OCP CAD Viewer for VS Code and the standalone ocp_viewer; Jupyter CadQuery is not covered yet
    - **from cad-viewer-widget 4.4.0** (was 4.3.0)
        - three-cad-viewer 5.2.2 (was 5.2.1): only `captureView` changes, which the widget does not use; nothing changes in the viewer
        - The npm package and the labextension carry the license texts of the code they bundle, and the npm package declares the license `BSD-3-Clause`

## Release v5.3.0 (20.11.2026)

- **Viewer changes**

    - **Features**
        - To measure a plugin's objects in JupyterLab, install the plugin in the Jupyter server's environment, which need not be the kernel's
        - `cursor_pivot` and `zoom_to_cursor` switch rotating around and zooming towards the cursor off separately, with `show`, `set_defaults`, `set_viewer_config` and the workspace config

    - **Changes**
        - `jupyter_cadquery` depends on `cad-viewer-widget>=4.3.0, <4.4` (was `>=4.2.0, <4.3`): cad-viewer-widget 4.3 brings three-cad-viewer 5.2 and the two cursor options
        - `jupyter_cadquery` depends on `ocp-viewer-core>=1.2.0, <1.3.0` (was `>=1.1.3, <1.2.0`): ocp-viewer-core 1.2.0 runs on ocp-tessellate 3.7, which brings the kernel plugins, and has the two cursor options

- **Inherited changes**
    - **from ocp-tessellate 3.7.0** (was 3.6.3)
        - Objects of CAD kernels other than OCCT are shown when the kernel's plugin is installed, alone or mixed with build123d, CadQuery and OCCT objects ([CAD kernel plugins](https://bernhard-42.github.io/ocp_viewer_docs/plugins/overview/)). The first plugin is [ocp-viewer-smlibpy](https://github.com/bernhard-42/ocp-viewer-smlibpy) for SMLib. Nothing changes for OCCT objects
        - An object nothing can draw is left out, passed directly or inside a list, tuple or dict, and its type is named once per show, e.g. `show: skipped smlibpy.shapes.Part (no kernel plugin installed?)`. `None` and other builtin values stay silent, like numbers and strings
        - Finding shared shapes no longer slows down with the square of their number
        - Fix: a face that cannot be meshed no longer shifts the ids of the faces and edges after it, so clicking a face or edge reports that one and the Properties tool measures that one
        - Fix: edges and vertices inside a located assembly are measured where they are drawn, not at the origin, and the view fits them where they are
        - Fix: a build123d builder (`BuildPart`, `BuildSketch`, `BuildLine`, `BuildSheet`) shown with `colors` is drawn in that color, not in its default color, and a part, sketch or sheet also takes the given `alphas`
    - **from ocp-viewer-core 1.2.0** (was 1.1.3)
        - The Distance and Properties tools measure objects of other kernels from that kernel's own geometry, through the kernel's plugin of the measurement backend. A distance between shapes of two kernels is one row saying so
        - `cursor_pivot` and `zoom_to_cursor` switch rotating around and zooming towards the cursor off separately; they are arguments of `show`, `show_object`, `show_objects`, `set_defaults` and `set_viewer_config`, and carry over from show to show
        - `set_viewer_config(shape_filter=...)` sets the topology filter, `"none"` (all), `"vertex"`, `"edge"`, `"face"` or `"solid"`, as the dropdown and the keys `a` / `v` / `e` / `f` / `s` do. Every new model resets it to `"none"`
        - A selection copied with the select tool holds the indices for one object and one kind as before, e.g. `6,16,7,17`. For several objects or kinds it holds one labelled line per object and kind, `# <object path> <kind>` followed by its indices, where it used to mix them into one list that selected the wrong shapes
        - `status()` reports the current selection (`selected`) and the last double-click pick (`lastPick`), each with a counter (`selection_seq`, `pick_seq`) that moves with every new one; a new model clears the last pick
        - A `show` with nothing it can draw prints `show: No CAD objects to show` and sends nothing, so the viewer keeps its model
        - Fix: the Properties tool and the Distance tool's center-to-center put the center of a cylinder or cone face on its axis at the face's middle, not at an end of the surface such as the top of a hole; the center of a planar face is its center of mass, not one of its corners
        - Fix: the Properties tool shows the vertex of a hyperbola, not its center
        - Fix: `progress=None` in `show`, `show_object`, `show_objects` and `show_all` shows no progress, as documented; it printed the default progress
        - Fix: `modes=Render.FACES` (one mode, not a list) applies to every object, as documented; it failed with "object of type 'Render' has no len()"
    - **from three-cad-viewer 5.2.1** (was 5.1.3)
        - A rotate drag that starts on the model turns the camera around the point under the cursor, one that starts on the background around the centre of the visible objects; a small black sphere marks the pivot while dragging. The wheel, trackpad pinch and middle-button drag zoom towards the cursor. Both are on by default; Reset and Recenter put the camera target back ([three-cad-viewer#48](https://github.com/bernhard-42/three-cad-viewer/pull/48), by @Xapphire13)
        - On a touchscreen, a one-finger drag rotates around the point under the finger; two fingers zoom and pan
        - The Info box lists the control type and how it rotates and zooms, and logs each change
        - A double-click picks what the hover highlights: it follows the topology filter (All / Vertex / Edge / Face / Solid), and the bounding box wraps the picked face or edge. A vertex gets a marker, and the info panel names the picked element and shows a vertex's coordinates. A second double-click on the same element removes the box. With the filter on All and the cursor on or near an edge, the edge is picked (vertices before edges, edges before faces); hide (`meta`) and isolate (`shift`) still act on the whole object
        - `lastPick` has the new fields `component`, the full path of what was picked, and `point`, the world coordinates of the double-clicked point, and it is sent on every double-click
        - **Breaking:** `lastPick.boundingBox` and `lastPick.boundingSphere` describe the picked face, edge or vertex, no longer its object; a vertex has a box of size zero. With the filter on Solid, for hide and isolate, for objects that are faces, edges or vertices themselves, and for clicks in the tree they are the object's box as before
        - With `cursor_pivot` on, `shift` + `meta` + double-click on the model no longer sets the camera target, since every rotation already turns around the point under the cursor; with `cursor_pivot` off it does, as before
        - Image faces and the back sides of faces and open shells can be clicked, highlighted and copied like any face ([vscode-ocp-cad-viewer#248](https://github.com/bernhard-42/vscode-ocp-cad-viewer/issues/248))
        - The status line shows the clicked point with the platform's copy key (`Cmd+C` on macOS, `Ctrl+C` elsewhere)
        - Selected vertices are drawn larger (8 px instead of 4), also while hovered
        - The help names the platform's modifier keys (`Cmd` / `Option` on macOS, `Win` on Windows, `Super` on Linux) and shows keys in code style
        - Geometry types in the status line and the Properties panel read `B-spline surface` instead of `bspline` or `BSplineSurface`, and `Surface of revolution` instead of `surface of revolution`
        - three.js r187 (was r184), postprocessing 6.39.6
        - Trackball: holding `a`, `s` or `d` no longer changes a drag to rotate, zoom or pan; these keys also reacted to typing elsewhere on the page, and `a` and `s` changed the shape filter at the same time
        - Fix: the topology filter keys `a` / `v` / `e` / `f` / `s` and the select tool's Escape and Backspace act only when the viewer has focus: Cmd-V, or a `v` typed elsewhere such as in a notebook cell, no longer sets the filter to Vertex, and Backspace in a text field no longer removes a selected element
        - Fix: the measurement panel stays fully inside the viewer when it reopens at its previous position after a new model, a smaller viewer or a larger result
        - Fix: turning the select tool off or pressing Escape reports the empty selection
        - Fix: toolbar tooltips and the grid menu are no longer cut off at the toolbar's bottom edge in Safari and other WebKit browsers ([three-cad-viewer#47](https://github.com/bernhard-42/three-cad-viewer/pull/47), by @Xapphire13)
        - Fix: object names containing `<`, `"` or `\` are shown literally, and their tree rows keep working
        - Fix: the view no longer jumps at the first rotation after a `quaternion` that is not exactly unit length, nor again after every Reset
        - Fix: switching the Studio background from a solid color back to Environment draws the environment again
        - Fix: the help names the filter key for all object types correctly, `a`, and shows scrollbars only when it does not fit
        - Fix: a two-finger pinch no longer rotates the view with the holroyd trackball
        - Fix: a long press on the viewer no longer selects it in Safari on iPad and iPhone
        - Fix: Escape with the filter dropdown open closes only the dropdown; the next Escape clears the selection or stops the animation. It used to clear the selection as well, and without a tool it did not close the dropdown

## Release v5.2.0 (13.10.2026)

- **Features**
    - New setting `python_enumeration` (default `True`) in `~/.jcq_config` and keyword `python_enumeration` of `show`, `show_object`, `show_objects` and `set_defaults` ([#242](https://github.com/bernhard-42/vscode-ocp-cad-viewer/issues/242)): repeated object names are numbered from 0 like Python indices - `Solid(0)`, `Solid(1)`, `Solid(2)` instead of `Solid`, `Solid(2)`, `Solid(3)`. `False` restores the former names. An existing `~/.jcq_config` has no such key and gets the default
    - Measured angles show their supplement as well, `60.000 (120.000)`: the distance tool's angle, and the properties tool's angle to XY of a face and of an edge's ends ([#236](https://github.com/bernhard-42/vscode-ocp-cad-viewer/issues/236)). A cone's half angle stays one number
    - `ColorMap.golden_ratio(..., hue_offset=0.0)` shifts where the golden-ratio color sequence starts, as a fraction of the colormap from 0 to 1; 0 gives the colors as before ([#222](https://github.com/bernhard-42/vscode-ocp-cad-viewer/issues/222))
    - `save_screenshot(..., timeout_s=2)` sets how long to wait for the file, in seconds
    - nanocct support (ocp-tessellate 3.6): `show()` handles shapes of build123d or CadQuery running on nanocct, and OCP and nanocct objects can be shown together. Where nanocct is installed it is the binding for everything that does not bring its own OCCT object, as in the other libraries of the ecosystem
    - **three-cad-viewer 5.1.3** (was 5.0.6)
        - Hovering a row of the tree highlights that object, or everything below a group: the faces of solids and faces, the edges of objects that have only edges, the vertices of objects that have only vertices ([#218](https://github.com/bernhard-42/vscode-ocp-cad-viewer/issues/218))
        - Ctrl/Cmd-C over the model copies the point under the mouse to the clipboard as `x, y, z` (4 decimals), and the status line shows `copied: x, y, z`. It follows the topology filter (All / Vertex / Edge / Face / Solid) and needs no click into the viewer first; it is off in explode mode, with a z-scale other than 1, and while an animation has moved the parts (Play or the time slider; Stop turns it back on, Pause does not) ([#243](https://github.com/bernhard-42/vscode-ocp-cad-viewer/issues/243))
        - Clip caps are hatched: neighbouring solids alternate the direction and spacing of the lines, which stay fixed to the clip plane while the view moves
        - Clip caps are outlined in the edge color while the Clip tab is active, also where caps of touching solids meet and, seen from behind, along the cut contour on the faces. The outline is drawn once the camera has been still for 150 ms

- **Changes**
    - `jupyter_cadquery` depends on `ocp-viewer-core>=1.1.0, <1.2.0` (was `>=1.0.10, <1.1.0`): ocp-viewer-core 1.1 runs on ocp-tessellate 3.6
    - The native-tessellator toggles are gone: `enable_native_tessellator()`, `disable_native_tessellator()`, `is_native_tessellator_enabled()` and `init_native_tessellator()` are no longer exported, `NATIVE_TESSELLATOR` in the environment no longer means anything, and importing `jupyter_cadquery` no longer prints "Found and enabled native tessellator.". ocp-tessellate dropped its native tessellator and `ocp_addons`, and ocp-viewer-core the toggles with it
    - Breaking: repeated object names are numbered from 0 by default (`python_enumeration`, above), so a tree path such as `/Group/Solid(2)` now names the third `Solid`, not the second. Animation tracks, saved states and selections that address such paths need the new names, or `python_enumeration=False` - as the setting, through `set_defaults` or as a show keyword - which restores the former names
    - Breaking, for scripts that import from the libraries directly: `ocp_tessellate` no longer re-exports OCCT classes (`ocp_tessellate.ocp_utils.TopoDS_Shape`, `ocp_tessellate.tessellator.gp_Pnt`, ...), import them from OCP or nanocct; `ocp_viewer_core.measure.get_center` returns `(x, y, z)` instead of a vertex
    - `cad-viewer-widget >=4.2.0, <4.3` (was `>=4.1.5, <4.2`): cad-viewer-widget 4.2 bundles three-cad-viewer 5.1.3 and ocp-viewer-core 1.1

- **Fixes**
    - The center distance between two build123d parts works; wires, shells, compsolids and compounds failed. The properties tool reports the length of a wire and the area of a shell
    - Reference points (centers of mass) of vertices, edges and compounds of faces, edges or vertices are right; they came out at the origin
    - An unknown matplotlib colormap name (`"mpl:nonexistent"`) is reported as unknown instead of as "not a linear segmented colormap"
    - An object whose `is_empty` is true is shown as the empty placeholder, like an empty list
    - A loaded animation no longer keeps the viewer redrawing the scene on every display frame until it is cleared - also while paused, stopped or never started - which cost constant CPU and GPU time in an idle viewer (three-cad-viewer 5.1.3, [three-cad-viewer #44](https://github.com/bernhard-42/three-cad-viewer/issues/44)). Resuming after a pause no longer jumps ahead by the time spent paused
    - In Safari and other WebKit-based browsers, graphics memory no longer grows to about 25 times the model's size, which let a few large shows crash the page (three-cad-viewer 5.0.7)
    - Clearing or replacing a model no longer leaks the orientation marker's graphics resources (three-cad-viewer 5.0.7)

## Release v5.1.0 (11.09.2026)

Jupyter CadQuery now builds on `ocp-viewer-core`, the Python half shared by all viewers of the OCP viewer family, and follows their defaults. It requires ocp-viewer-core 1.0.10 and cad-viewer-widget 4.1.5; `ocp_vscode` is no longer a dependency ([#126](https://github.com/bernhard-42/jupyter-cadquery/issues/126)).

### Breaking changes

- `reset_camera` defaults to `Camera.KEEP` (was `"reset"`): a further `show` keeps the camera. Use `reset_camera=Camera.RESET` for the old behaviour
- `ticks` defaults to 5 (was 10), as in the other viewers
- `modifier_keys` gains `alt` and is one map per platform: `{"macOS": {...}, "default": {...}}`. On Windows and Linux `meta` is the Alt key and `alt` the Windows key by default; an old flat map is still read
- `reset_camera=True` is deprecated, use `Camera.RESET`

**Note:** an existing `~/.jcq_config` keeps its stored values for `reset_camera`, `ticks` and `modifier_keys`. Delete the file or edit these entries to get the new defaults.

### Changes

- Animation uses the shared `Animation` class: `animation = Animation(); animation.add_track(...); animation.animate(speed)`, see [Animation](https://bernhard-42.github.io/ocp_viewer_docs/animation/). `AnimationTrack` with `cv.add_track` still works but is deprecated
- Animation works under "Run All Cells"
- `status()`, `set_viewer_config()`, `save_screenshot()` etc. also address cell viewers: a named sidecar, else the default sidecar, else the viewer of the last `show`
- `export_html(filename, title=..., viewer=...)` is back ([#122](https://github.com/bernhard-42/jupyter-cadquery/issues/122)), for cell viewers and sidecars. The exported page measures on the mesh and keeps the viewer's mouse control. On some systems the page has to be served by a web server instead of opened from the file system
- Keyboard shortcuts drive the focused viewer, e.g. `A` axes, `g` grid, `p` perspective, `1`-`8` views (numpad layout, `5` iso), `T`/`C`/`M`/`Z`/`S` tabs, `D`/`P`/`I` tools, `Space` play/pause, `h` help. Tooltips show the keys
- Hide-undo: `meta` + double-click on empty space brings the last hidden object back
- Hidden and shown paths of the tree are kept for the next `show`
- A sidecar viewer fills its panel. `cad_width` and `height` together set its aspect ratio
- Dependency upper caps only within the viewer family: `jupyterlab <5`, `cad-viewer-widget <4.2`, `ocp-viewer-core <1.1` ([#128](https://github.com/bernhard-42/jupyter-cadquery/issues/128))
- The README covers installation and first run only; everything else is in the [documentation](https://bernhard-42.github.io/ocp_viewer_docs/viewers/jupyter_cadquery/overview/)

### Fixes

- A translation track with constant values keeps the object at that offset ([#103](https://github.com/bernhard-42/jupyter-cadquery/issues/103))
- Notebooks converted with `nbconvert` show their viewers ([#109](https://github.com/bernhard-42/jupyter-cadquery/issues/109))
- `set_viewer_config(reset_camera=...)` works, and the active tab survives the next `show`
- `status()` returns the `zebra_*` and `studio_*` values; `timeit` accepts an int
- `modifier_keys` from `~/.jcq_config` is applied, and accepted by `set_viewer_config`
- `set_viewer_config(..., viewer="name")` configures the named sidecar
- The pin-as-PNG button appears in cell viewers again
- `theme` and `grid_font_size` are stored settings
- Replay's step box no longer hides its last row behind a horizontal scrollbar (Windows)
- On Windows a sidecar with `glass=False` no longer flickers

## Release v5.0.0 (07.08.2026)

Jupyter CadQuery moves to the new viewer stack: cad-viewer-widget 4 (three-cad-viewer 5), ocp_vscode 4 and ocp-tessellate 3.4. It requires JupyterLab >= 4.6.2.

**Note:** This release was never published and is superseded by 5.1.0

### Changes

- Studio tab: physically based rendering with environment maps, shadows, ambient occlusion and tone mapping; per-object PBR materials via `materials`/`modes` (threejs-materials); all `studio_*` options in `show`, `show_object` and `set_viewer_config`
- Zebra tab and the `zebra_*` options
- Much better scaling for large models, always-on hover highlighting with a status bar, and an always available topology filter (three-cad-viewer 5)
- `show` and `show_object` signatures aligned with ocp_vscode 4 (`grid_font_size`, `analysis_tool`, `show_locals`, `update`)
- `analysis_tool="distance" | "properties" | "select"` starts a show with the tool activated
- `reset_camera` accepts the camera presets (`Camera.ISO`, `Camera.TOP`, ...)
- The viewer is reused across `show` calls (no flicker) and renders directly into the target `tab`
- Clip and zebra settings keep their values across shows on the same viewer
- `save_screenshot` saves the viewer as PNG ([#124](https://github.com/bernhard-42/jupyter-cadquery/issues/124))

### Fixes

- `show()` without a viewer name falls back to a cell viewer when the default sidecar has been closed
- Requests from the kernel to the measurement backend use timeouts, so a stuck backend cannot hang `show()`
- `Collapse` enum and `replay` adapted to ocp_vscode 4

## Release v4.0.2 (17.04.2025)

### Fixes

- Fixed the cad-viewer-widget dependency to 3.0.2 and the installation verification instructions

## Release v4.0.1 (17.04.2025)

### Changes

- Restructured the installation documentation, Dockerfile and binder setup
- Protected the measurement backend endpoints with a per-session API key and exposed the Jupyter port to the kernel

### Fixes

- Injected the `Collapse` enum into cad-viewer-widget so `viewer.collapse` returns the enum

## Release v4.0.0 (14.04.2025)

Jupyter CadQuery 4 is a complete re-architecture: it is now a thin integration layer that reuses [OCP CAD Viewer for VS Code](https://github.com/bernhard-42/vscode-ocp-cad-viewer) (`ocp_vscode`) for the show logic and configuration, [ocp-tessellate](https://github.com/bernhard-42/ocp-tessellate) for tessellation, and [cad-viewer-widget](https://github.com/bernhard-42/cad-viewer-widget) (based on three-cad-viewer) for rendering. `show` therefore behaves the same in JupyterLab and in VS Code.

### Changes

- `show`, `show_object`, `show_all` and the config system (`set_defaults`, `workspace_config`, ...) now mirror the ocp_vscode API, including the `Camera` and `Collapse` enums
- **Measurement tools** (distance, properties) computed by an exact OCCT backend, implemented as a Jupyter server extension
- Auto display of CadQuery and build123d shapes; replay mode ported to ocp-tessellate
- Support for viewer `aspect_ratio`; `show` returns the viewer object
- Build system migrated from setup.py to pyproject.toml with hatchling

### Breaking changes (see the migration section in the README)

- `mate_scale` replaced by `helper_scale`; `control` replaced by `orbit_control`; `reset_camera` and `collapse` take enums instead of booleans/strings; `default_edge_color` renamed to `default_edgecolor`
- `PartGroup`, `Part`, `Faces`, `Edges`, `Vertices` classes removed - use CadQuery or build123d assemblies
- `select_clipping`/`select_tree` replaced by `viewer.tab = "clip" | "tree" | "material"`
- The voila based standalone viewer, HTML export and `webcol_to_cq` were removed; docker support reduced to a Dockerfile

## Release v3.5.2 (03.01.2023)

### Changes

- Default python now is 3.10
- Add support for `Compound`s with mixed shape types
- Aligned `show_object` with `CQ-Editor` (e.g. support `options` dict)
- Improved [build123d](https://github.com/gumyr/build123d) support
- Add support for my private `Alg123d` library (a thin facade on top of `build123d` to remove all implicit behavior and give control back to the user)

### Fixes

- OCCT bug with helix: If height = 2 \* pitch, `GCPnts_QuasiUniformDeflection` returns 2 points only. Jupyter CadQuery detects this and uses `GCPnts_QuasiUniformAbscissa` instead

## Release v3.4.0 (18.10.2022)

Support for [build123d](https://github.com/gumyr/build123d) (experimental).

## Release v3.3.0 (18.09.2022)

This version changes the default view angle, hence the change of the minor version number. If you want to keep the old view behaviour of _Jupyter CadQuery_ for existing models, use `up="L"` (L as in legacy) as `show` parameter directly or via `set_defaults`.

### Changes:

- Changed view button orientation behaviour:
  - up="Z" now works like FreeCAD, Onshape, ... with isometric view changed and buttons adapted (e.g. front is now defined differently!)
  - up="Y" works like "Fusion 360" in "y up" mode
  - up="L" works like the old z up mode of Jupyter CadQuery
- Logo and hexapod example adapted to new view behaviour

### Fixes:

- Fixed default parameters of `exportSTL`

## Release v3.2.2 (21.08.2022)

No feature change, change dependency to cad-viewer-widget 1.3.5 which fixes using ipywidgets 7.7.2

## Release v3.2.1 (20.08.2022)

No feature change, just re-released 3.2.0 since a deployment error happened with 3.2.0 to Pypi

## Release v3.2.0 (13.08.2022)

### New features:

- Support of **y-axis as camera up** axis like in Fusion 360
- Support for **alpha channel for colors**.
  **Note:** Transparent objects in WebGL are tricky and sometimes don't render at the right depth of the object.
  Jupyter CadQuery uses the following algorithm:
  - First draw all opaque objects with the correct depth information
  - Then draw all transparent objects.
    Unfortunately, WebGL does not support depth info for transparent objects, see https://stackoverflow.com/a/37651610
    Impact: Transparent objects might be fully or parts drawn at a wrong depth level.
    Nevertheless, I decided to support alpha channel

### Fixes:

- Top level bounding box returned numpy values which broke export to HTML

## Release v3.1.0 (08.07.2022)

### New features:

- **Performance**
  - Change exchange of shapes and tracks from Python to Javascript to binary mode
  - Introduced LRU cache for tessellation results (128MB default)
  - Introduced LRU cache for bounding box calculation
  - Introduced multiprocessing for large assemblies (10s to 100s objects)

- **Step reader**
  - Added import function for STEP files into CadQuery assemblies preserving names and colors (for colors, best effort only, since Jupyter CadQuery does not support colored faces)
  - Added save_assembly/load_assembly to quickly save and load parsed STEP files in a binary BRep

- **Animation system**
  - Introduced slider for animation
  - Added animated explode mode for CadQuery assemblies based on Animation system

- **Bounding Box**
  - Removed OCCT bounding box algorithm and created a fast and precise top level bounding box after tessellation via numpy
  - Show bounding box (AABB) on tree click or cad view double click

- **CAD view**
  - Element isolation
    - Added feature to isolate elements (shift double click or shift click on navigation tree)
    - Isolated objects are centered around the center of elements bounding box
  - Added highlighting of tree nodes when element picked
  - Added remove elements via navigation tree (meta click)

- **UI**
  - Introduced light progress bar for assemblies
  - Parameters cad_width, tree_width and height can be changed after view is opened
  - Introduce glass mode
  - Hide checkbox options behind a 'More' menu for small CAD viewers
  - Enable auto-dark mode according to browser setting (added 'browser' mode to theme keyword)
  - Added highlighting for the most recent selected view button
  - Added tree collapsing/expanding buttons
  - Extend help for new features

### Fixes:

- Change radio button behaviour to standard behaviour
- Send notifications for changed "target" parameter
- Fixed slider color for Safari
- Fixed scrollbar for Firefox
- Fixed initial zoom for views wider than high
- Fixed get_pick to support cq.Assembly

## Release v3.0.0 (24.02.2022)

### New features

- **Performance**
  - By removing the back and forth communication from pythreejs (Python) to Javascript (threejs), the new version is significantly faster in showing multi object assemblies.

- **CadQuery feature support**
  - Supports the latest **CadQuery Sketch class**.

- **New CAD View Controller**
  - Besides the _orbit_ controller (with z-axis being restricted to show up) it now also supports a **trackball controller** with full freedom of moving the CAD objects. The trackball controller uses the holroyd algorithm (see e.g. [here](https://www.mattkeeter.com/projects/rotation/)) to have better control of movements and avoid the usual trackball tumbling.

- **A full re-implementation of Sidecar**
  - Sidecars will be **reused** based on name of the sidecar
  - Supports **different anchors** (_right_, _split-right_, _split-left_, _split-top_, _split-bottom_).
  - Sidecars opening with anchor _right_ will adapt the size to the the size of the CAD view

- **WebGL contexts**
  - In a browser only a limited number of WebGL context can be shown at the same time (e.g. 16 in Chrome on my Mac). Hence, _Jupyter-CadQuery_ now thoroughly tracks WebGL contexts, i.e. **releases WebGL context** when sidecar gets closed.

- **Replay mode**
  - Supports **CadQuery Sketch class**.
  - Replay mode now can **show bounding box** instead of result to compare step with result.

- **New features**
  - _Jupyter-CadQuery_ now allows to show **all three grids** (xy, xz, yz).
  - `show_bbox` additionally shows the bounding box.
  - CAD viewer icons are scalable svg icons.
  - Clipping supports an **intersection mode**.
  - The animation controller is now part of the Javascript component.
  - export_html exports the whole view (with tools) as a HTML page
  - export_png export the CAD view (without tools) as a PNG

- **Fixes**
  - more than I can remember (or am willing to read out of git log) ...

## Release v2.2.1 (07.10.2021)

- **New features**
  - The docker container now supports Viewer mode (added new flags `-v` and `-d`)

- **Fixes**
  - Fix [#47](https://github.com/bernhard-42/jupyter-cadquery/issues/47) Unable to see cadquery.Assembly when top level object of an Assembly is empty
  - Fix [#52](https://github.com/bernhard-42/jupyter-cadquery/issues/52) add `zoom` to ignored attributes for `reset_camera=False`
  - Fix [#53](https://github.com/bernhard-42/jupyter-cadquery/issues/53) Replaced `scipy` with `pyquaternion` for less heavyweight dependencies (and since CadQuery dropped `scipy`)

## Release v2.2.0 (28.06.2021)

- **New features**
  - A new Viewer component based on [`voilà`](https://github.com/voila-dashboards/voila) allows to use _Jupyter-CadQuery_ as viewer for any IDE
  - Dark theme support
  - Tessellation normals can be rendered now for inspection
  - _Jupyter-CadQuery_ now has a logo, which is show as 3D objects when CAD viewer starts in (both sidecar and new Viewer)
  - `set_sidecar` can now immediatly start the viewer (parameter `init`)

- **Changes**
  - `show` has new parameters
    - `ambient_intensity`: set ambient light intensity
    - `direct_intensity`: set direct light intensity
    - `default_edgecolor`: set default edge color
    - `render_normals`: render normals
  - During tessellation, normals are normalized
  - Defaults system now lives in `jupyter_cadquery.defaults` and is more consistent
  - Lean scrollbars are now default (`mac_scrollbar` parameter)
  - Rendering timer restructured with finer granular selection

- **Fixes**
  - Hidden edges are now visible in transparent view
  - Fixed reset camera logic between different calls to `show`
  - Optimized bounding box calculation
  - Double scrollbars removed
  - Fix html export (including OrbitControls fix)

## Release v2.0.0 (06.03.2021)

- **New features**
  - _Jupyter-CadQuery_ supports the latest _CadQuery 2.1_ with _OCP_ (note, it will not run with the _FreeCAD_ version of _CadQuery_).
  - Uses JupyterLab 3.0 which has a new extension deployment system which simplifies the installation of `Jupyter-CadQuery` drastically (see below)
  - It supports the new [CadQuery Assemblies](https://cadquery.readthedocs.io/en/latest/assy.html)
  - Splits UI and shape rendering and shows a progress bar during rendering, especially useful for large assembblies
  - If you install `cadquery-massembly` (see below) then the class `MAssembly` (meaning "Mate base Assembly") is available, which is derived from `cadquery.Assembly` but similar to `cqparts` or FreeCad's `Assembly4` works with mates to manually connect instead of constraints and a numerical solver.
  - Comes with an animation system to simulate models built with `MAssembly`

- **Changes**
  - Deprecates _Jupyter-CadQuery_'s `Assembly` (too many assemblies in the meantime) and has renamed it to `PartGroup` (no semantic change). `Assembly` can still be used with warnings at the moment.
  - Does not test or change the `cqparts` support since the project doesn't seem to be active any more

## Relase v2.1.0 "Performance Release" (07.04.2021)

- **New features**
  - Complete new tessellator class. Significantly faster (for a 15MB STEP file it reduced the rendering time from 3 min to <10 sec)
  - Mesh quality is calculated as in FreeCad (sum of bounding box x-, y-, z-widths divided by 300 times deviation parameter)

- **Changes**
  - Pan speed is adapted to object size sum of bounding box x-, y-, z-widths divided by 300)
  - Replay warnings can be suppressed now (`replay(warning=False)`)
