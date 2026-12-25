# ParallaxRailBerth

[配布ZIPをダウンロード](./ParallaxRailBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Align Godot Parallax2D background cues at declared camera stops while standardizing scroll-speed presets.**

When a background sprite is reauthored, a marker can move inside its repeated strip. Changing scroll_scale can also shift the scene at an important camera stop; directly copying the old scroll_offset may misalign cues. This offline tool finds a shared set of approved horizontal scroll scales and adjusted offsets, preserving exact periodic marker phase (or exact screen-relative position on a non-repeated axis) at declared stops.

Synthetic city: six distinct old scales → two approved scales (0.25 and 1.0), all 18 protected cue checks correct, 18 would differ if using chosen scales and new anchors without rebasing old offsets. Weighted change 664, total absolute offset movement 512 sixteenth-pixel ticks (=32 px). This is a checkpoint contract: speed changes intentionally alter motion BETWEEN declared stations. No continuity, full-interval equality, seam-free texture or coverage guarantee.

## Usage

Python 3.10+ core uses standard library. Installed Godot 4 with Parallax2D to open generated projects (tested 4.8). Pillow/ReportLab only for the overview. No accounts, network, paid API or audio.

    python3 parallax_rail.py examples/city.spec.json plan.json
    python3 project_export.py examples/city.spec.json plan.json demo

Open demo/project.godot in Godot and press F5. Left/right arrows pan the illustrative world; paired darker/brighter strips are old/new backgrounds and small flags are the authored cues. The flags are asserted to match phase at declared stops, not arbitrary camera positions. The project is a synthetic standalone demonstration, **not a patch to an existing game scene**. Copy recommended scroll_scale.x = scale16/16 and scroll_offset.x = offset16/16 to your own compatible layer after reviewing the report. Existing game files are not inspected or changed.

Headless verification using real saved TSCN, real Camera2D movement and Parallax2D nodes:

    godot --headless --path demo --audio-driver Dummy --rendering-method gl_compatibility --quit-after 240 -- --report=/absolute/path/to/new-report.json

A prebuilt city and reverse project is in proof/. Project creation checks exact plan recomputation; if HOLD or stale/tampered, no output folder is created. Earlier files never overwritten.

## Input / units

All spatial protected anchor and scroll-offset fields use integer **1/16-pixel ticks**. Scales use integer 1/16 multiplier ticks (16=1.0). screen_x is **integer pixel screen_offset.x**, i.e. the camera's adjusted screen top-left in the supported fixed-zoom, untransformed setup, not camera center. The user supplies the station values and old/new marker positions.

- scales16: up to 10 approved multipliers in [-32,64] (-2..4).
- layers: up to 12; old_scale16, old_offset16, period in pixels (1..4096 repeating or 0 non-repeat); allowed_scales16; inclusive offset_bounds16; integer scale_weight/offset_weight 0..1000.
- checks: 1..16 ID'd stations per layer, screen_x in [-32768,32768], old_anchor16/new_anchor16 local x. Repeated cue anchors lie inside one period; for nonrepeat the local coordinate can be signed. Offset range [-131072,131072] ticks.
- Only preserve declared checkpoint phase or linear position. A new anchor is the user's explicit coordinate after art changes; no automatic image analysis.
- Objective: minimum number of distinct chosen scale presets, then weighted total absolute scale/offset tick movement, then total absolute offset movement, then lexical (scale16, offset16) in input layer order. Minimum found within supplied choices/bounds. Conflicting phase residues or out-of-bounds offsets produce candidate rejection reasons. HOLD if no feasible scale/offset for a layer.

## Scope

Horizontal Parallax2D, follow_viewport=true, scale=(1,1), zero rotation, no autoscroll, no script-time mutation, no active scroll/camera limits, untransformed parents, camera zoom=1 and no camera smoothing/snap. Repeat size stays unchanged. Actual native phase representative can jump by a full period; equivalent periodic cue copies are treated as the same semantic marker. A nonrepeat layer requires exact screen-relative position. The demo uses illustrative strips, does not certify GPU rendering, visible repetitions or viewport coverage. Real game rigs, texture seam quality, custom camera logic, limits/zoom/scrolling updates and other versions/platforms untested.

Godot already provides Parallax2D scroll_scale/scroll_offset. This is a discrete jointly constrained authoring support task. Unlike SpritePhaseBerth (animation-frame cycle handoff), RangeBerth (PathFollow curve), PatternMoor (SVG pattern phase) and CameraSill (camera zoom/limits), the preserved quantity here is the marker's screen-relative phase at user-chosen camera stations. No novelty/patent or market-demand claim.

    bash tests/verify_release.sh /absolute/path/to/new-proof-dir

METHODS.md, VERIFICATION.md, Overview.pdf. Synthetic art only, MIT.
