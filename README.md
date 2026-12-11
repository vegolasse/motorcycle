# Vintage motorcycle, built part by part

Live viewer: https://vegolasse.github.io/motorcycle/


Source: `motorcycle.png` (4-view sheet: side, three-quarter, top, front).
Final asset: `motorcycle.glb` (265,272 triangles after clean-up; 272,175 in the fictor export, 9 meshes, 11 PBR materials, 16.0 MB).
Assembly model (fictor / modelling-tool): `vintage-motorcycle-4a31fa`, revision 17.

## Coordinate frame
The side view was calibrated in fictor as an orthographic blueprint: 0.002628 m/px, origin at
pixel (434, 467), giving a 2.10 m long bike with 0.684 m wheels and a 1.435 m wheelbase.
Z up, metres, nose towards -Y. Every part, whatever tool made it, was placed in this frame.

## Step 1: isolating the parts (openai/gpt-image-2.6-sunburst)
The crops of the sheet were sent as references, with one prompt per part. That gave 8 images in 30 to 48 s each, $0.487 in total.

| Image | Used for |
|---|---|
| engine | Tripo input |
| fuel tank | Tripo input |
| saddle | Tripo input |
| wheel (side-on) | proportions of rim/hub/spokes for fictor |
| fenders | section and arc for the Blender sweep |
| frame + girder fork | tube routing for fictor (positions read from the original side view) |
| handlebar + headlight | bar sweep, lamp profile for fictor |
| exhaust + rack | pipe route, silencer shape, rack layout for fictor |

Note: 4 of the 8 came back with a transparent background without being asked. That suited Tripo.

## Step 2: tool per part

| Part | Tool | Why this tool | Result |
|---|---|---|---|
| Engine (inline four, finned barrels, valve gear, carb, crankcase covers) | **Tripo** HD v3.1, image to model, detailed geometry, PBR | Hundreds of small cast details on a compact solid object, which is Tripo's strength. Building it from primitives would take hours and still look like a blockout. | 148,570 tris, very faithful incl. textures. Decimated 50% to 74k in Blender. ~2 min. |
| Fuel tank | **Tripo** HD v3.1, 40k faces | Smooth organic shell; the pinstripe and filler cap belong in a texture. | 38,824 tris, pinstripe in the texture. ~80 s. |
| Saddle | **Tripo** HD v3.1, 40k faces | Organic leather with rivets and worn surface. | 39,991 tris; height squashed to 75% to match the side-view thickness. ~60 s. |
| Wheels: tyres, rims, drum hubs, 36 laced spokes each | **fictor**: revolve + radial array | 2 mm wire spokes melt in image-to-3D, and wheels need exact circles at the blueprint axle positions. A lathe plus 4 x 9 arrayed spokes (cross lacing) is exact and light. | The first try used fictor's `tyre` primitive. It is a closed disc and hid the spokes, so it was replaced with a lathed ring profile. |
| Frame, girder fork, rack, centre stand, footrests, fender stays | **fictor**: curves with thickness | Tubes are sweeps. Positions are read off the calibrated blueprint so they meet the Tripo engine/tank. | The top tube was re-routed under the tank once the Tripo tank was in place. |
| Handlebars, grips, levers | **fictor**: curves | Swept tube, read from the front and top views. | OK. |
| Headlight (shell, bezel, reflector, lens) | **fictor**: revolve | Solid of revolution. | The open lathe surfaces were culled in GLB viewers (see-through lamp), so the materials were made double-sided. |
| Exhaust header + silencer | **fictor**: curve + revolve | Pipe sweep plus a lathed can with fishtail. | The first silencer profile ran in the wrong direction (self-intersecting), so it was re-entered. |
| Front and rear fenders | **Blender headless** (bmesh sweep + solidify + bevel) | Parametric sheet metal: a crowned U-section swept through an exact arc (radius clearance over the tyre, start/end angles from the blueprint). That is a few lines of bmesh plus modifiers. | 5.8k tris each, clean on the first run. |
| Saddle springs, girder-fork spring | **Blender headless** (helix curves with bevel, ground ends) | Exact helices; Tripo would produce blobs. | Clean on the first run. |
| Tripo post-processing | **Blender headless** | Decode meshopt GLBs, turn 180 degrees, scale to blueprint size, place, decimate. Heavy Tripo GLBs have crashed fictor's importer before. | All three placed within the blueprint outline. |

## Step 3: assembly and texturing (fictor)
- Imported the 3 Tripo parts and the Blender fenders/springs into the fictor model that already held the procedural parts.
- Checked against the side blueprint with `compare`. The outline overlay matches wheels, tank, saddle, engine and lamp. The IoU number (6%) is meaningless because the `painted` mask picked only the engine out of the photo.
- Joined parts by finish: `painted_steel`, `nickel_plate`, `exhaust`, `rubber`.
- Texturing: `smart_material worn_paint` (black, 2048) on painted steel, `smart_material cast_iron` on the exhaust, and `generate_texture` scratches/noise for nickel, spring steel, rubber, glass and reflector. Tripo parts keep their own PBR maps.
- Exported GLB (pivot at base centre).

## Step 4: finishing pass (Blender headless)
fictor's GLB importer had kept only the base-colour map of the Tripo materials. A Blender pass re-attached the
original normal and roughness/metal maps and stored textures as JPEG. Size went from 20.0 MB to 16.0 MB.
The same pass fixed two Tripo artefacts on the tank that showed as a white band under it:
- the unseen underside had been textured near-white, so bright texels of down-facing faces were repainted black (86k texels);
- the contact shadow in the source image had become a thin flat plate at the tank's base, so 6,903 faces were deleted.

## Known gaps
- No drive chain, rear sprocket, gearbox/magneto between the engine and the seat post, or brake rods.
- Tripo credit usage was not read back; image generation cost $0.487.

## Step 5: web page
- `index.html` shows `motorcycle.glb` with `<model-viewer>` 3.5.0 (view presets, turntable, loading progress), plus the tool summary and this decision log with images.
- Hosted on GitHub Pages: https://vegolasse.github.io/motorcycle/. It is deployed by `.github/workflows/pages.yml` on every push to `main`.
- Run locally: `python3 -m http.server 8799` in this folder, then open http://localhost:8799/.

## Fix after review: smart materials were not applied
fictor's `smart_material` on a joined, multi-material part only sets the part's `default` region. Every face of the joined
`painted_steel` and `exhaust` kept its old region material (`black_paint`, the fender paints, `steel_dull`), so the frame, fenders and
exhaust had shipped as flat colours. Fixed with `assign_material` for each region. The enamel layer stack was then re-tuned:
the thin tubes made the curvature mask treat almost everything as an edge, which turned the paint grey.
