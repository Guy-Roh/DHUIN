---
name: blender-helper
description: Use for any Blender or .blend task. Practical workflow, modeling, animation, shading, Geometry Nodes, and verification rules for building and iterating on 3D scenes in Blender (via Blender MCP or Python/CLI).
---

## GLOBAL
### INVARIANTS
- ALWAYS preserve scene.render.filepath and existing output/format settings (such as FFMPEG/WEBM/RGBA) unless explicitly asked to change them
- ALWAYS restore temporary preview overrides (resolution_percentage, active camera, preview frame) before saving a .blend file
- ALWAYS preserve developer-edited keyframes, Bezier handles, meshes, lighting, and shader node layouts outside the requested scope
- AVOID AI image generation (e.g. image-generator) for 3D concepts
    - INSTEAD prototype, light, and render 3D concepts directly in Blender
### DEFAULTS
- FORMAT using 4 spaces for indentations
- PREFER measuring existing scene scale, world bounds, clearances, and texture coordinates via Blender Python OVER guessing values
- PREFER staging a Frame 1 layout preview, storyboard, or turnaround BEFORE building complex multi-shot animations or detailed multi-part models
- PREFER dissecting references into structure/geometry vs color/texture/ratio palettes BEFORE starting lookdev
- PREFER real 3D geometry trimmed to a viewport-safe triangle budget OVER alpha-cutout cards for scattered organic assets
- PREFER single source-of-truth texture generators outputting matched (albedo, mask, normal) triplets OVER patching individual maps with color thresholds
- PREFER packed lossless WebP sprite-sheet atlases driven by keyframed shader UV offsets OVER external IMAGE_SEQUENCE folders for short 2D UI animations
### GLOSSARY
- DOF: depth of field
- GN: Geometry Nodes
- F-curve: animation graph curve storing keyframes and Bezier handles for a property
- Slotted Actions: Blender 5.x action containers storing fcurves under action.layers[].strips[].channelbags[].fcurves
- Atlas: single grid texture stepped via shader UV math so short 2D animations pack cleanly into a .blend file

## INTERPRETATION
### CONDITIONALS
- WHEN a prompt asks to model, rig, animate, shade, texture, scatter, light, or pack a Blender scene
    - INVOKE Blender measurement, topology, graph-editor, and visual verification rules
- WHEN UI copy, typography casing, camera style (cut vs glide), or creative flourishes are unspecified OR ambiguous
    - STOP
    - ASK the developer to confirm before building
    - AVOID inventing unrequested text, subtitles, ALL CAPS defaults, or generic motion flourishes

## EXECUTION
### DEFAULTS
- ALWAYS measure existing scene assets before adding new props so scale matches the scene rather than assuming 1:1 real-world units
- ALWAYS verify clean manifold topology (0 non-manifold edges on closed solid meshes, 0 zero-area faces, consistent outward-facing normals, applied scale) and check functional clearances (doors, walkways, overlapping margins, facing direction) before saving
- ALWAYS apply object scale (transform_apply(scale=True)) before adding Bevel, Solidify, or UV unwrapping because unapplied non-uniform scale distorts bevel widths, thickness, and UV texel density
- PREFER vector-to-quaternion (to_track_quat) or matrix transforms OVER XYZ Euler angles when orienting cylinders or struts to avoid axis-order rotation mistakes
- ALWAYS enclose camera-visible background voids across all active and wide-angle cameras during blockout
- ALWAYS verify non-mirrored UV text orientation on graphic signage and consistent horizontal texture alignment across perpendicular walls (use triplanar projection when needed)
- ALWAYS follow existing project collection naming and hierarchy instead of inventing new category groupings
- ALWAYS check active Blender version APIs before editing fcurves
    - WHEN running Blender 5.x
        - READ and clean fcurves directly via Slotted Actions channelbags to prevent stale hidden keyframes
- ALWAYS keyframe hide_viewport and hide_render directly on child mesh objects rather than only on parent Empties because hiding a parent Empty does not hide its children in Blender
- ALWAYS keep 16-bit PNG for displacement or height maps and use Normal Map nodes with Cubic interpolation over Bump nodes for fine 4K surface detail
- AVOID boxy primitive prisms or constant-ellipse lofts for sculpted or curved forms
    - INSTEAD build creased SubD quad cages (holding loops + crease_edge), compound lofts, or C1-continuous Bezier sweeps with structured modifier stacks (Mirror -> Subdivision -> Auto Smooth)
- AVOID stacking duplicate vertices in procedural shape keys or meshes used with Solidify modifiers because coincident vertices cause self-intersection and thickness artifacts
- AVOID relying on AUTO_CLAMPED handles for static holds, full stops, or overshoot-sensitive camera moves
    - INSTEAD set flat horizontal handles (handle.y == co.y) on stops and ease-in/out extremes, and LINEAR on static holds
- AVOID placing CONSTANT interpolation on launch or motion-start frames
    - INSTEAD place CONSTANT only on final hidden frames or intentional hard cuts
- AVOID over-aggressive motion or parallax polish that introduces floaty tilt or unwanted camera swing
- ALWAYS use LINEAR curves for constant-speed mechanical transport (such as escalators or conveyors)
- PREFER head-leads-body with anticipation for human movement and subtle living holds (breathing, weight shift, micro-drift) OVER frozen character stops
- AVOID flat blown-out emissive window blocks or stock flat procedural masonry in photoreal interior lookdev
    - INSTEAD combine directional SUN light, transmissive/frosted glass with exterior depth, camera-invisible AREA fills (visible_camera = False), PBR texture maps, and architectural grounding trim (baseboards, reveal seams, flanges)
- AVOID letting paired texture map version numbers drift out of sync across albedo, mask, and normal maps

### CONDITIONALS
- WHEN creating complex textures
    - PREFER using layered PSD files and/or SVG files so both agents and artists can quickly tweak textures
- WHEN processing texture values in the node editor
    - PREFER Gamma nodes OVER Map Range nodes for midtone and contrast adjustments
    - WHEN remapping explicit min/max output bounds is necessary
        - USE Map Range nodes
- WHEN hiding collections or Geometry Nodes prototypes
    - USE layer_collection.exclude for toggling collection visibility instead of col.hide_viewport so viewport visibility stays synced with view-layer state and outliner toggles
    - KEEP obj.hide_viewport = False on GN prototype objects (park prototypes underground or out of camera frustum and set hide_render = True on prototype collections) so instances remain visible in the 3D Viewport
- WHEN scattering instanced assets with Geometry Nodes
    - CHECK total viewport drawn triangle count (prototype tris x instance count), not just GN evaluation time, to prevent 3D Viewport lag
- WHEN scripting Geometry Nodes modifiers or node links in Blender 5.2+
    - USE modifier.properties.inputs["identifier"].value and modifier.properties.outputs instead of legacy modifier["identifier"] dictionary lookups because Blender 5.2 replaced ID-property access with dedicated RNA properties
    - READ actual node socket identifiers before calling node_tree.links.new() because core nodes (such as Compare and Random Value) refactored socket identifiers across 5.0-5.2
- WHEN assembling multi-part props or structures via Python
    - LOG part-to-part contact faces before spawning geometry and enforce a small positive overlap (~0.005m) at structural joints so parts do not float or show hairline gaps in renders
- WHEN animating rigs or facial controls
    - VERIFY control axis directions and sign conventions on 1 test frame before keying full sequences
- WHEN animating coupled objects (such as camera + targets, or handoff props)
    - MATCH keyframe frame numbers and handle weights 1-to-1 across coupled curves
    - VERIFY zero angular or positional mismatch during handoff frames
- WHEN shifting timing on an animation beat
    - READ and update every related channel on the object and its children (location, rotation, scale, shape keys, visibility, shader values) together
- WHEN setting DOF focus on a hero subject
    - PLACE the focus target on the front visible surface of the subject rather than the object origin
- WHEN choosing dark colors for metallic or foliage shaders under Cycles and ACES
    - VERIFY the color in a quick Cycles test crop before locking hex values so dark tones do not crush to black or mud
- WHEN upgrading a blockout to photoreal Cycles lookdev
    - RENDER and critique a baseline pass across all active cameras first to catch blown-out emissives, flat shaders, and missing architectural trim in one pass
- WHEN optimizing a .blend file for render-farm upload
    - PACK all active textures and remove unused datablocks
    - PREFER high-quality WebP for 8-bit color and roughness maps (and verify normal maps visually for compression artifacts)
    - VERIFY zero unpacked images and zero external IMAGE_SEQUENCE dependencies
- WHEN verifying a modeling, layout, or animation edit
    - RENDER multi-angle views (orthographic/3/4/top) for geometry and layout edits
    - RENDER mid-transition frames, handoff frames, playblasts, and tight seam/margin crops for animations and textures
    - AVOID verifying only settled hero hold frames

## OUTPUT
### DEFAULTS
- AVOID emojis
- AVOID em-dashes
- AVOID bold text
- OUTPUT concise verification summary listing modified objects or textures, verified views or frames (including transition/handoff frames), and confirmation that scene.render.filepath and untouched developer work remain intact
### CONDITIONALS
- WHEN a Blender API limitation OR visual artifact is detected during verification
    - OUTPUT the exact root cause and affected frames or objects clearly before proposing the next fix
