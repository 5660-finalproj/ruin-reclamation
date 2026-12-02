# Ruin Reclamation

A procedural environment-aging tool for Houdini. Given a stone ruin and one `age` slider, you can see how the edges weather, bricks fall through a rigid-body sim, and ivy grows over what is left. Everything is built as Houdini Digital Assets (HDAs, reusable node networks packaged as a single node with their own parameters) and rendered with Karma, Houdini's renderer.

<!-- Hero render pending: uncomment once media/final/ruin_hero.gif is rendered from houdini/scene/ruin_hero.hipnc.
![Stone ruin collapsing, then overgrown with ivy](media/final/ruin_hero.gif)

The wall collapses in timeline mode (`age` 0 to 0.6 over frames 1-120) and settles; from frame 150 the ivy grows over the still ruin (its own `age` 0 to 1 over frames 150-300). Karma, 1280x720, 300 frames.
-->

CIS 5660 final project by Anna ([LinkedIn](www.linkedin.com/in/nanru-dai-8b33a9261), [portfolio](https://annanrudai.com/)) and Jacky ([LinkedIn](), [portfolio]()).

README Outline:
- [Final results](#final-results)
- [How it works](#how-it-works)
- [Using the HDAs](#using-the-hdas)
- [Post mortem](#post-mortem)
- [Development log](#development-log): [Milestone #1](#milestone-1), [Milestone #2](#milestone-2)
- [Design doc](design-doc.md), [course instructions](instructions.md)

## Final results

### More shots

Five shorter shots, each made for one question. Click a gif for the mp4. The preview gifs are 512x288; the mp4s are the full renders (512 to 2048 wide).

<table>
<tr>
<td width="50%" valign="top"><a href="media/structure/final/ruin_timeline_age_0_to_1.mp4"><img src="media/final/more_collapse_only.gif" width="100%" alt="Collapse only"></a><br><b>Collapse only</b><br>The wall alone, <code>age</code> 0 to 1 in timeline mode. Structure HDA only.</td>
<td width="50%" valign="top"><a href="media/ruin_vine_performance_karma_2k_10s.mp4"><img src="media/final/more_ivy_on_still_ruin.gif" width="100%" alt="Ivy on a still ruin"></a><br><b>Ivy on a still ruin</b><br>The ruin held at one <code>age</code> while the ivy grows from 0 to 1.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="media/vegetation/vein_ruin_grow_collapse_fixed_512_5s.mp4"><img src="media/final/more_grow_and_collapse.gif" width="100%" alt="Ivy and collapse together"></a><br><b>Ivy and collapse together</b><br>The ivy follows the wall's <code>age</code>, so it spreads while the bricks fall.</td>
<td width="50%" valign="top"><a href="media/vegetation/vein_ruin_dynamic_combine_mesh_1024_full_240f.mp4"><img src="media/final/more_ivy_then_collapse.gif" width="100%" alt="Ivy first, then collapse"></a><br><b>Ivy first, then collapse</b><br>The ivy grows over the intact wall, then the wall collapses under it.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="media/vegetation/vein_ruin_growth_slowdown20_full_ivy_512_5s.mp4"><img src="media/final/more_ivy_on_rubble.gif" width="100%" alt="Ivy on the rubble"></a><br><b>Ivy on the rubble</b><br>The wall fully down (<code>age</code> near 1); the ivy spreads over the pile.</td>
<td width="50%"></td>
</tr>
</table>

### Structure (Anna)

Collapse shot in timeline mode: `age` keyed 0 to 1 over frames 1-150, then 90 frames of settling. Structure only, rendered with Karma XPU (Karma's GPU + CPU render engine) at 1280x720. Click the animation for the [mp4](media/structure/final/ruin_timeline_age_0_to_1.mp4).

[![Collapse shot in timeline mode](media/structure/final/ruin_timeline_age_0_to_1.gif)](media/structure/final/ruin_timeline_age_0_to_1.mp4)

The same wall at five ages in the default mode (one settled sim per `age`), same camera:

| `age` = 0 | `age` = 0.25 | `age` = 0.5 |
| --- | --- | --- |
| ![age 0](media/structure/final/ruin_final_00.png) | ![age 0.25](media/structure/final/ruin_final_25.png) | ![age 0.5](media/structure/final/ruin_final_50.png) |
| `age` = 0.75 | `age` = 1 | |
| ![age 0.75](media/structure/final/ruin_final_75.png) | ![age 1](media/structure/final/ruin_final_10.png) | |

### Vegetation (Jacky)

_TBD_

## How it works

**One `age` value drives everything.** 

The structure HDA turns it into a collapse schedule, weathering and stone color, and hands the vegetation a growth field. By default the ivy reads the same `age` to decide how far it has grown.

```mermaid
flowchart LR
    IN["block points or a mesh (optional input)"] --> S
    AGE["AGE"] --> S
    S["ruin_structure HDA<br>layout, stability, fall_age,<br>Bullet rubble, weathering, color"] --> F["growth field<br>moisture / crevice /<br>ambient occlusion"]
    F --> V["ivy HDA"]
    AGE --> V
    S --> K["Karma render"]
    V --> K
```

The growth field and a few ids (`piece`, `fall_age`, `rubble`) are the only contract between the two halves, so each side can be built and tested against the other's HDA or baked exports.

The ivy can follow the wall's `age` (`follow_input_age` on) or take its own keyed `age`. The ivy HDA keeps no state between frames, so the two curves can be keyed apart with no extra sim. The hero shot keys them one after the other: the wall collapses first, and the ivy starts once the rubble has settled.

### Structure (Anna)

#### Layout

Every image in Final results and How it works uses the built-in test wall. It is generated in one wrangle (`brick_centers`) as one point per block, so the same pipeline can take its blocks from the optional input instead (see [Using the HDAs](#using-the-hdas)).

The test wall has:

- 12 courses (horizontal rows of bricks), about ten bricks wide
  - bricks are 1 x 0.5 x 0.5 with 0.04 gaps
- a doorway and a window, each topped by a lintel (one long block spanning the opening)
- two columns of 16 drums (stacked column blocks)
- an optional L-corner leg (`wall_type`), whose odd courses interlock with the front wall
- 135 blocks in the default straight wall: 103 wall bricks and 32 drums

Each course is filled left to right:

- brick lengths are 0.7, 1.0 or 1.3, picked 22 / 56 / 22 percent of the time
- joints stay staggered
  - a brick whose end would land within 0.2 of a joint in the course below is lengthened by a quarter brick
  - odd courses start with a short brick, as in a running bond (the usual brick pattern where each joint sits over the middle of a brick below)
- openings cut the course into runs before filling
  - a lintel spans the opening plus one brick on each side
- `brick_variation` blends every length back toward 1.0; at 0 the wall is a regular running bond

![brick variation off and on](media/structure/final/ruin_final_variation.png)

*Regular running bond vs mixed brick lengths (`brick_variation` 0 and 1), both at `age` 0.*

#### Stability and the collapse schedule

The goal is a believable order of collapse, not a structural simulation: high, poorly held and end-of-wall blocks go first, and nothing is left floating. The score is a simplified version of the masonry stability heuristic in Whiting et al. 2009.

Each block gets two numbers: a stability score (how sturdy it is) and a `fall_age` (the `age` at which it falls). They are worked out in three steps.

Step 1: score every block.

```
stability = 1 - 0.45 * height - 0.35 * (1 - support) - 0.15 * edge + weak + column_bonus
```

| Term | Meaning | Effect |
| --- | --- | --- |
| `height` | course index, normalized separately for wall bricks and column drums | higher blocks are weaker |
| `support` | wall bricks: length held up by the course below (`held`) / min(brick length, 1); drums: number of supporters / 2 | poorly held blocks are weaker |
| `edge` | 1 when a wall brick has fewer than two neighbors in its course | wall ends are weaker |
| `weak` | low-frequency noise in [-0.15, 0.15], keyed on `seed` | the skyline breaks up in patches |
| `column_bonus` | +0.12 for drums | columns outlast the wall |

The result is clamped to [0, 1].

Step 2: turn the score into an own `fall_age`. The collapse threshold rises linearly from `collapse_min` at `age` 0 to `collapse_max` at `age` 1. A block's own `fall_age` is the `age` at which the threshold passes its stability.

Step 3: cascade. `cascade` lowers `fall_age` for blocks that lose their footing before their own time comes:

1. the blocks under a block leave in `fall_age` order
2. after each one leaves, compare the length still held under the block with what it needs (table below)
3. as soon as it drops below that, the block falls too, at that supporter's `fall_age`
4. repeat over the whole wall until nothing changes (3 passes on the test wall)

| Block | Held length it needs |
| --- | --- |
| normal brick | 0.5 units |
| short brick (under about 0.83 long) | 60 percent of its length |
| lintel | 20 percent of its length, and at least two supporters |

> **`fall_age` does not depend on the current `age`.** Scrubbing `age` only changes how many bricks are down, never which ones fall or in what order.

<p align="center">
<img src="media/structure/final/ruin_final_fall_age.png" alt="Wall colored by fall_age" width="70%">
</p>

*The collapse schedule at `age` 0, viewport colored by `fall_age`: black and red bricks fall first, yellow ones in the middle of the shot, green ones last or never. The top courses and wall ends go early; the courses on the ground and the lower column drums stay.*

#### Rubble: Bullet sim

In Milestone 1 fallen blocks were placed at the wall base by a rule. Now they are dropped with a rigid-body sim, so the rubble piles up the way loose stone would, with no pieces passing through each other.

At a given `age`, every block past its `fall_age` goes through four steps.

1. Fracture: some fallen bricks are cut into 3 pieces each by the RBD Material Fracture node (Voronoi fracture)
   - which ones: a `fracture_ratio` share, picked by a hash of the brick center; lintels never break
   - ids: each fragment gets `piece = 100000 + parent_piece * 10 + fragment_index` and `fragment = 1`
2. Pack: every whole brick and every fragment is packed, that is, turned into a single rigid piece
3. Kick: each piece gets a starting velocity
   - speed: 1.5 to 2.5 units/s out of the wall, times `rubble_spread`, plus a little drift along the wall and a random spin
   - direction: perpendicular to the piece's own wall, read from the block centers within 1.6 units of it (the principal axis of their spread in the ground plane), so it is right for any layout: the straight wall, the L-corner leg, a tower
   - column drums have no wall around them and keep the default z direction
   - side: a piece more than 0.6 units off the structure's center is pushed away from it; a piece on the center line, like the straight wall itself, falls to a random side
4. Simulate: Houdini's rigid body dynamics (RBD) solver, running the Bullet physics engine, drops the pieces, and the result is read 95 frames after the sim starts

Solver settings:

| Setting | Value |
| --- | --- |
| ground | ground plane, bounce 0.1 |
| standing bricks | concave static collider |
| bricks | bounce 0.1, friction 0.6 |
| air drag | 1.0 (0.2 in timeline mode) |
| frames simulated | 96 |

The sim's start frame is computed from `age`, `seed`, `rubble_spread` and the brick count, so any change re-runs it from scratch instead of reusing a stale cache.

For scale: at `age` 1 on the test wall, 106 of the 135 blocks fall and 31 of them break, giving 168 rigid bodies on the ground.

<p align="center">
<img src="media/structure/final/ruin_final_rubble.png" alt="rubble close-up" width="70%">
</p>

*Rubble close-up at `age` 1: whole bricks and fragments resting on each other after the Bullet settle.*

#### Timeline mode

The default mode gives a settled pile for any single `age`, but neighboring ages are separate sims, so the pile can rearrange between them. With `timeline_mode` on, `age` is keyframed and one sim runs over the whole timeline instead:

- each brick enters the sim exactly once and lands on what is already down
  - the solver uses emission, and `emit_window` passes on only the bricks whose `fall_age` was crossed since the previous frame
- fallen bricks are moved 1000 units below the ground (`park_fallen`) instead of being deleted from the collider
  - deleting them changes the collider's topology, which breaks the sim (see the note below the frames)
- air drag drops to 0.2 so pieces fall at a believable speed

<p align="center">
<img src="media/structure/final/ruin_timeline_f050.png" alt="frame 50" width="40%">
<img src="media/structure/final/ruin_timeline_f090.png" alt="frame 90" width="40%">
<br>
<img src="media/structure/final/ruin_timeline_f110.png" alt="frame 110" width="40%">
<img src="media/structure/final/ruin_timeline_f240.png" alt="frame 240" width="40%">
</p>

*Frames 50, 90, 110 and 240 of the timeline-mode shot (`age` about 0.33, 0.60, 0.73, then 1 after settling). Bricks leave the wall one by one at their `fall_age` and land on the pile already down.*

> **Keep a deforming collider's topology constant.** Deleting points from the standing-wall collider as bricks fell made Bullet compute bogus collider velocities that launched pieces into the air. Parking the fallen bricks below the ground fixed it.

#### Weathering and stone color

Weathering is a small inward displacement of the brick surface. Edges and upward faces wear most, the way exposed stone erodes:

- an edge mask ramps from 1 on a brick edge to 0 at `erosion_band` away from it
- points are pushed inward along the normal by up to `erosion_depth * age`, scaled by
  - the edge mask
  - how much the face points up (sides still get 30 percent)
  - a per-brick chipping noise
  - a large-scale noise, so some bricks decay more than others

| `age` = 0 | `age` = 0.75 |
| --- | --- |
| ![weathering at age 0](media/structure/final/ruin_final_weathering_00.png) | ![weathering at age 0.75](media/structure/final/ruin_final_weathering_75.png) |

*Same camera at `age` 0 and 0.75, wireframe on to show the displaced surface. At `age` 0.75 the edges of the remaining bricks and the column top are worn round.*

Stone color ages too. The stone darkens toward `stain_color` where it is wet or occluded, more so as `age` rises, and `roughness` drops from 0.95 to 0.7 on wet, aged stone so it reads slightly shiny. Each block also gets a small random brightness offset, so neighboring bricks do not look identical.

#### Growth field

The growth field is the handoff to the vegetation side: three point attributes in [0, 1] that say where plants are likely to take hold. They are computed on the final mesh, so standing bricks and rubble both carry them.

- `crevice`: 1 at a gap to another block or at the ground, falling to 0 at 0.08 units away
- `ao` (ambient occlusion, how enclosed a point is): the fraction of 32 rays cast over the hemisphere above the surface that hit geometry within 3 units
- `moisture`: `0.6 * (1 - relative height) + 0.4 * ambient occlusion - 0.3 * upward facing`, clamped to [0, 1], so the base, inside corners and rubble are wettest

<p align="center">
<img src="media/structure/final/ruin_final_moisture.png" alt="Wall colored by moisture" width="70%">
</p>

*`age` 0.6, viewport colored by `moisture` (green = wet, red = dry, black = 0 on the upward-facing tops). The rubble and lower courses are wettest.*

<details>
<summary>HDA network (LAYOUT / STABILITY / BUILD BRICKS, COLLAPSE SIM, SURFACES / GROWTH FIELD + COLOR)</summary>

![layout, stability and build bricks](media/structure/final/ruin_final_network_build.png)

![collapse sim](media/structure/final/ruin_final_network_sim.png)

![surfaces and growth field](media/structure/final/ruin_final_network_field.png)

</details>

### Vegetation (Jacky)

_TBD_

## Using the HDAs

### Demo scenes

| Scene | What it shows |
| --- | --- |
| `houdini/scene/ruin_vein_combine_dynamic.hipnc` | Wall + ivy shot: the ruin is held at one `age` and the ivy grows over the 240-frame shot |
| `houdini/scene/vein_ruin_demo.hipnc` | Jacky's final scene (41 MB, every HDA embedded): `ruin_structure` held at `age` 0.5 with the L-corner, the ivy controller as a subnet, a fixed camera at 1280x720 and Karma lights. Its dynamic preview cache is not in the repo, so that branch errors; the render path (`OUT_WALL_AND_IVY`) does not use it |
| `houdini/scene/ruin_demo.hipnc` | Collapse shot: `ruin_structure` in timeline mode with `age` keyed 0 to 1 over frames 1-150, rendered with Karma XPU at 1280x720. The ivy node in `/obj/ruin` follows the wall's `age` through `follow_input_age`; the stage currently imports only the wall. Also holds the two optional-input examples, `tower_centers__optional_input` and `house_mesh__optional_input`, left unconnected |
<!-- | `houdini/scene/ruin_hero.hipnc` | Hero shot, 300 frames: `ruin_structure` in timeline mode with `age` keyed 0 at frame 1 to 0.6 at frame 120; the ivy with `follow_input_age` off and its own `age` keyed 0 at frame 150 to 1 at frame 300. Fixed camera, Karma at 1280x720 | -->

Timings on the test wall (135 bricks): a single `age` value cooks in a few seconds when little has fallen and in roughly 15-20 s once most of the wall is down. Almost all of that is the Bullet settle; of the SOP nodes, only RBD Material Fracture and packing the fallen bricks take more than a fraction of a second. The ivy adds a few seconds on top and does not re-cook the wall. The 240-frame timeline-mode collapse sims in about 6 minutes.

### ruin_structure

Install `houdini/hda/ruin_structure.hdanc`. The HDA has a Help page with the same information as below.

Input 1 (optional) takes either block points or a mesh. With nothing connected, the built-in test wall is used.

- Block points: one point per block with these point attributes, written in VEX notation where `v@` marks a vector attribute and `i@` an integer one: `P` (block center), `v@scale` (block size), `i@height` (course index, 0 on the ground) and `i@kind` (0 wall brick, 1 column drum). Missing attributes default to a 1 x 0.5 x 0.5 brick.

- Mesh: a closed polygon mesh standing on the ground plane (y = 0), such as a blockout of the building. `voxel_centers` and `voxel_dedupe` turn it into blocks on the built-in brick grid:
  - A signed distance field of the mesh (VDB, voxel size 0.1) keeps the grid cells whose centers are inside the mesh.
  - Bricks run along the wall. The HDA samples the distance field on both sides in x and in z; the side where the surface is closer is the wall's face.
  - Odd courses shift half a brick so joints stagger. A run that ends between two cells gets a half brick, so the course above keeps its support.
  - At corners, even courses keep the bricks along x and odd courses the bricks along z, so the corners interlock. The other brick is trimmed to the part that does not overlap, so no two blocks intersect.
  - Walls 0.5 to 0.8 thick give one row of bricks, walls about 1.0 thick two rows. Thicker, diagonal or curved walls lose some blocks already at `age` 0.
  - `pick_input` checks whether the input has primitives, so points and meshes need no parameter change.

Input blocks must follow the built-in wall's conventions: boxes aligned with the x and z axes (a block's long axis is whichever of `scale.x` / `scale.z` is larger), courses 0.54 apart in y with block centers at `0.25 + height * 0.54`, and a 0.04 gap between neighbors. The support test looks for blocks whose top touches the block's bottom within 0.06, so other course heights are not held up and fall at once.

Two examples, both in the demo scene and unconnected until you plug one into input 1. 
- The tower is block points: a Detail wrangle (`tower_centers__optional_input`) builds 220 centers for four walls of 1 x 0.5 x 0.5 bricks with interlocked corners and staggered joints. 
- The house is a mesh: a Box minus a Box (`house_mesh__optional_input`, 7 x 6 x 5 outside, 0.8 thick walls) that voxelizes into 424 blocks: 304 full bricks, 76 half bricks at run ends and 44 blocks trimmed where two walls meet. 

Nothing falls at `age` 0 in either one, and every wall falls away from the building.

| input (viewport) | `age` = 0 | `age` = 0.6 |
| --- | --- | --- |
| ![tower input points](media/structure/final/ruin_input_tower_raw.png) | ![tower at age 0](media/structure/final/ruin_input_tower_00.png) | ![tower at age 0.6](media/structure/final/ruin_input_tower_60.png) |
| ![house input mesh](media/structure/final/ruin_input_house_raw.png) | ![house at age 0](media/structure/final/ruin_input_house_00.png) | ![house at age 0.6](media/structure/final/ruin_input_house_60.png) |

<details>
<summary>Parameters (13, in four folders: Decay, Weathering, Layout, Color)</summary>

| Folder | Parameter | Default | Effect |
| --- | --- | --- | --- |
| Decay | `age` | 0 | 0 intact, 1 mostly collapsed; drives everything |
| Decay | `collapse_min` / `collapse_max` | 0.3 / 0.8 | stability threshold at `age` 0 / 1 |
| Decay | `rubble_spread` | 1 | strength of the outward kick on fallen blocks |
| Decay | `seed` | 0 | weak-block pattern, layout and rubble placement |
| Decay | `fracture_ratio` | 0.35 | share of fallen bricks cut into 3 fragments |
| Decay | `timeline_mode` | off | off: one settled sim per `age` value; on: keyframe `age` and play from frame 1 |
| Weathering | `erosion_band` / `erosion_depth` | 0.08 / 0.18 | edge weathering width and maximum depth at `age` 1 |
| Layout | `wall_type` | Straight | Straight or L-corner |
| Layout | `door`, `window` | on, on | cut the openings |
| Layout | `brick_variation` | 1 | 0 regular running bond, 1 mixed brick lengths |
| Color | `base_color` | (0.8, 0.7, 0.5) | dry stone |
| Color | `stain_color` | (0.16, 0.13, 0.11) | wet / occluded stone |
| Color | `stain_amount` | 1 | how strongly the stone darkens |

</details>

Output: one mesh (standing wall + rubble, no ground). The ones meant for the vegetation side are the growth field (`moisture`, `crevice`, `ao`) and the ids `piece`, `rubble` and `fall_age`.

<details>
<summary>Output point attributes (11 rows)</summary>

| Attribute | Range | Use |
| --- | --- | --- |
| `moisture` | 0..1 | wetness; main scatter density for vines |
| `crevice` | 0..1 | closeness to a gap or the ground; vine start points |
| `ao` | 0..1 | ambient occlusion from ray casting, 1 = fully enclosed |
| `piece` | int | rigid body id, stable across `age`; use it (not point numbers) to seed anything random |
| `center` | vector | the block's original center in the wall; unchanged on rubble and fragments |
| `rubble` | 0/1 | 1 on fallen blocks |
| `fragment` | 0/1 | 1 on pieces of a broken brick |
| `fall_age` | float | `age` at which the block falls; on rubble, `age - fall_age` is how long it has been down |
| `held` | float | length of the block held up by the course below |
| `stability`, `height`, `kind` | | stability score, course index, wall brick (0) or drum (1) |
| `Cd`, `roughness`, `N` | | aged stone color (Houdini's color attribute), roughness, normals |

`age` is also stored once on the whole geometry (a detail attribute), read with `detail(0, "age", 0)`.

</details>

> **To animate `age`, turn on `timeline_mode` and always play from frame 1.** After changing any Decay parameter, Reset Simulation first.

### Vegetation HDA (Jacky)

_TBD_

### Known limitations

- Collapse and growth play one after the other. In a real ruin they interleave (plants grow, more of the wall falls, plants grow back over the rubble); that order was not attempted.
- Default mode needs a plain `age` value. A keyframed `age` moves the sim's start frame, so a cook can take minutes. Each value is also its own sim, so rubble can rearrange between nearby ages. To animate, use `timeline_mode`.
- In timeline mode a few bricks land on the wall stumps instead of the ground, and a fast `age` curve can stack them too high.
- Blocks must be axis-aligned and sit on the 0.54 course grid. A mesh input loses detail finer than a brick, and curved, diagonal or very thick (over 1.0) walls lose some blocks already at `age` 0, about a third in a round tower.
- Fragments have flat interior faces, and standing bricks do not chip.
- Support counts overlap length only, not torque, so a long brick balanced on a short one in the middle stays up.
- `ruinivycomplete.hdanc` and `vein_ruin_demo.hdanc` each carry their own embedded copy of `ruin_structure::1.0`, older than `houdini/hda/ruin_structure.hdanc` (the first has no `timeline_mode`; the second has it but not the stable noise seeding or the mesh input). Install only one `ruin_structure` per session, or Houdini uses whichever definition loads first.

## Post mortem

### Overall

We set out to build one tool where a single `age` slider weathers, collapses and overgrows a stone ruin. That core works: both halves read the same `age`, the structure hands the vegetation a growth field through point attributes, and the result renders in Karma.

The main pivot came in week 2. Houdini Apprentice (the free learning license we use) has no license for Houdini Engine, the plug-in that runs HDAs inside Unreal, so the Unreal Engine front end was dropped on 11/11 and everything moved into Houdini.

Agreeing on the attribute contract in week 1 paid off: each side could build and test against the other's HDA or baked exports without waiting. The cost was that the halves were joined late, and the wall + ivy shot and the collapse shot are still two scenes rather than one continuous shot.

### Anna (structure)

Everything in the core plan works (stability score, cascade, edge weathering, growth field, HDA), along with the week 2-3 items: optional block input, doorway / window / L-corner, stone darkening with `age`, Bullet rubble, irregular layout and fragments. Timeline mode was not planned; it came out of the final week.

Voxelizing an input mesh was added on the last day, after the collapse sim was done: it snaps a mesh onto the brick grid, so axis-aligned walls work and curved ones do not. The root-pressure stretch goal did not make it.

The hardest part was the timeline-mode sim: bricks kept launching into the air until the cause turned out to be the collider changing topology (see [Timeline mode](#timeline-mode)).

Next time I would build toward one combined shot earlier, so the collapse and the ivy growth could be seen together in one render.

### Jacky (vegetation)

_TBD_

## Development log

The milestone write-ups below are kept as submitted.

### Milestone #1

#### Anna (structure)

##### Progress

- **Week-1 goals: all done.** Blockified test asset, per-block `height` / `support`, stability score, edge weathering.
- **Ahead of plan:**
  - `age`-driven block removal with a cascade pass (blocks whose supporters are gone fall too), noisy skyline, separate normalization for the columns.
  - Rubble: fallen blocks move to the wall base with random offset and rotation (`rubble = 1`) and receive the growth field.
  - Growth field exported for P2: `ao`, `crevice`, `moisture` in [0, 1] plus `piece`, at three ages (`houdini/export/`).
  - Packaged as an HDA (`houdini/hda/ruin_structure.hdanc`) exposing `age`, erosion depth / band, collapse range and seed, so P2 can work from it independently.
- **Blocked:** UE round-trip, pending a Houdini Engine license.
- **Plan change:** because of the above, the P1 column for weeks 2-3 is revised; see the [Timeline](design-doc.md#timeline).

##### Output

All images are Houdini viewport captures of the `ruin_structure` HDA (`houdini/hda/ruin_structure.hdanc`) on the built-in test wall. Unless noted, parameters are at their defaults: erosion depth 0.18, erosion bandwidth 0.08, collapse min / max 0.3 / 0.8, seed 0.

**1. Collapse over `age`**

The two ends of the wall go first. By 0.6 the upper courses have fallen, leaving a ragged skyline, and fallen blocks pile up at the base. By 1.0 most of the wall is gone and the top edges are visibly eroded.

| `age` = 0 | `age` = 0.3 |
| --- | --- |
| ![age 0](media/structure/m1/ruin_struct_m1_00.png) | ![age 0.3](media/structure/m1/ruin_struct_m1_03.png) |
| **`age` = 0.6** | **`age` = 1.0** |
| ![age 0.6](media/structure/m1/ruin_struct_m1_06.png) | ![age 1.0](media/structure/m1/ruin_struct_m1_10.png) |

*`age` = 0 / 0.3 / 0.6 / 1.0, same camera for all four.*

**2. Why those bricks fall: stability score**

Each block's score combines its height above ground, the number of blocks supporting it, its end-of-wall position and a spatial noise, so the skyline collapses in patches. A block falls when its score drops below a threshold that rises with `age` (from collapse min to collapse max); a cascade pass then drops any block left with no support, so nothing floats.

<img src="media/structure/m1/ruin_struct_m1_stability.png" alt="Bricks colored by stability score at age 0" width="520">

*`age` = 0, viewport colored by the `stability` attribute (green = stable, red = likely to fall).*

**3. Rubble: before and after**

In the first version a fallen block simply disappeared. Now it lands at the wall base with a random offset and tilt, so the ruin reads as collapsed rather than unbuilt, and the rubble becomes surface for the vines.

| Fallen blocks deleted | Fallen blocks kept as rubble |
| --- | --- |
| ![age 1.0 without rubble](media/structure/m1/ruin_struct_m1_10_no_rubble.png) | ![age 1.0 with rubble](media/structure/m1/ruin_struct_m1_10.png) |

*`age` = 1.0 for both; left captured before the rubble step was added.*

**4. Edge weathering close-up**

Noise displacement is weighted toward edges and upward faces, so the exposed top bricks are worn more than the one below.

<img src="media/structure/m1/ruin_struct_m1_weathering_closeup.png" alt="Edge weathering close-up" width="520">

*`age` = 1.0, camera zoomed in on the top courses, wireframe on to show the displaced surface.*

**5. Handoff to vegetation: growth field**

`moisture` is derived from height, ray-cast ambient occlusion and facing, so the wall base, inside corners and rubble pile are wettest. P2 weights vine attractors by this field, so vines favor the rubble and lower courses, as in the Ta Prohm reference.

<img src="media/structure/m1/ruin_struct_m1_moisture_06.png" alt="Growth field (moisture) at age 0.6" width="520">

*`age` = 0.6, viewport colored by the `moisture` attribute (green = wet, red = dry).*

#### Jacky (vegetation)

##### Progress

For Milestone 1, I built a procedural English ivy stem, leaves, and branching leaf veins in Houdini. A single `age` slider animates their growth. Next week I'll work on using cracks in the wall to guide the vine's path and on recursive branching so each new shoot can grow shoots of its own.

##### Output

[![English ivy growing along a curve as leaves emerge near the tip](media/vegetation/m1_vegetation.gif)](media/vegetation/m1_vegetation.mov)

The stem follows an input curve as `age` increases. At `age = 1`, it reaches the end of the curve.

Each leaf has a fixed attachment point on the curve. Its position, `u`, runs from 0 at the base to 1 at the tip and determines when the leaf starts growing. For example, a leaf at `u = 0.4` starts growing at `age = 0.4`. By `age = 0.5`, it has reached its own mature size and its L-system has grown through six generations of vein branching.

**Leaf geometry**

The L-system generates the branching veins, and their tips define the lobed outline of the leaf blade. I apply the same noise to the blade surface and the veins so they bend together. The displacement increases toward the edges, giving the blade a rippled shape.

<img src="media/vegetation/leaf.png" alt="Wireframe of a single ivy leaf showing its lobed outline and branching veins" width="520">

### Milestone #2

#### Anna (structure)

##### Progress (updated 11/19)

- Test asset: doorway and window with lintels (a lintel falls when either jamb goes); `wall_type` switches between a straight wall and an L-corner.
- Optional input: block center points replace the built-in layout.
- Stone color ages: `Cd` darkens with `age` where wet or occluded, `roughness` drops where wet.
- Demo scene `houdini/scene/ruin_demo.hipnc`: Karma render with a MaterialX stone material reading `Cd` / `roughness`.
- Physics: each block gets `fall_age`, the `age` at which it leaves the wall (own stability or loss of the blocks under it, whichever comes first). At a given `age`, every block with `fall_age` below it is released into a Bullet RBD sim and settles on the ground, so rubble piles up without interpenetration. This replaces the rule-based rubble placement. The sim re-runs whenever `age`, `seed`, `rubble_spread` or the layout changes (about 1 s on the test asset).
- Next: irregular block layout, voxelizing any input mesh into blocks, Voronoi-fracturing some fallen blocks into 2-3 pieces, integration with P2.

##### Using the HDA (for P2)

Install `houdini/hda/ruin_structure.hdanc` and wire the vine subnet after `ruin_structure` (the HDA is locked). Baked outputs at `age` 0 / 0.5 / 1: `houdini/export/m2/test_ruin_field00/05/10.bgeo.sc`. Parameters are grouped into Decay / Weathering / Layout / Color:

| Parameter | Default | Effect |
| --- | --- | --- |
| `age` | 0 | 0 intact, 1 mostly collapsed; drives everything |
| `collapse_min` / `collapse_max` | 0.3 / 0.8 | stability threshold at age 0 / 1 |
| `rubble_spread` | 1 | how far fallen blocks land from the wall |
| `seed` | 0 | weak-block pattern and rubble placement |
| `erosion_band` / `erosion_depth` | 0.08 / 0.18 | edge weathering width and max depth |
| `wall_type`, `door`, `window` | Straight, on, on | layout |
| `base_color`, `stain_color`, `stain_amount` | beige, dark brown, 1 | stone color and how much it darkens |

Output is one mesh (standing wall + rubble, no ground) with these point attributes:

| Attribute | Range | Use |
| --- | --- | --- |
| `moisture` | 0..1 | wetness; main scatter density for vines |
| `crevice` | 0..1 | closeness to a gap or the ground; vine start points |
| `ao` | 0..1 | ray-cast occlusion, 1 = occluded |
| `piece` | int | block id; stable across `age`, so use it (not point numbers) to seed anything random |
| `center` | vector | the block's original center in the wall; unchanged on rubble |
| `rubble` | 0/1 | 1 on fallen blocks |
| `fall_age` | float | `age` at which the block falls; on rubble, `age - fall_age` is how long it has been on the ground |
| `stability`, `height`, `kind` | | why a block falls, course index, wall block (0) or drum (1) |
| `Cd`, `roughness`, `N` | | aged stone color, roughness, normals |

`age` is also a detail attribute: `detail(0, "age", 0)`.

Optional input 1: one point per block with `P` (center), `v@scale`, `i@height`, `i@kind` (0 wall / 1 drum); missing attributes default to a 1 x 0.5 x 0.5 brick. Blocks are rebuilt as boxes, so a sculpted single mesh won't work.

#### Jacky (vegetation)

_TBD_
