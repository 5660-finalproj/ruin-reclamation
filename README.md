# Ruin Reclamation

A procedural environment-aging tool for Houdini. Given a stone ruin and one `age` slider, you can see how the edges weather, bricks fall through a rigid-body sim, and ivy grows over what is left. Everything is built as Houdini Digital Assets (HDAs, reusable node networks packaged as a single node with their own parameters) and rendered with Karma, Houdini's renderer.

<!-- Hero render pending: re-render after the synced wall + ivy scene is done.
![Stone ruin overgrown with ivy](media/final/ruin_and_ivy_final.gif)

Wall and ivy together: one `age` drives both the collapse and the ivy growth. Rendered with Karma.
-->

CIS 5660 final project by Anna (structure) and Jacky (vegetation).

README Outline:
- [Final results](#final-results)
- [How it works](#how-it-works)
- [Using the HDAs](#using-the-hdas)
- [Post mortem](#post-mortem)
- [Development log](#development-log): [Milestone #1](#milestone-1), [Milestone #2](#milestone-2)
- [Design doc](design-doc.md), [course instructions](instructions.md)

## Final results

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

The structure HDA turns it into a collapse schedule, weathering and stone color, and hands the vegetation a growth field. The ivy reads the same `age` to decide how far it has grown.

```mermaid
flowchart LR
    AGE["age"] --> S
    IN["block points (optional input)"] --> S
    S["ruin_structure HDA<br>layout, stability, fall_age,<br>Bullet rubble, weathering, color"] --> F["growth field<br>moisture / crevice /<br>ambient occlusion"]
    F --> V["ivy HDA"]
    AGE --> V
    S --> K["Karma render"]
    V --> K
```

The growth field and a few ids (`piece`, `fall_age`, `rubble`) are the only contract between the two halves, so each side can be built and tested against the other's HDA or baked exports.

### Structure (Anna)

#### Layout

The built-in test wall has 12 courses (horizontal rows of bricks) about ten bricks wide (bricks 1 x 0.5 x 0.5 with 0.04 gaps), a doorway and a window, each topped by a lintel (one long block spanning the opening), and two columns of 16 drums (stacked column blocks). `wall_type` adds an L-corner leg whose odd courses interlock with the front wall. The default straight wall has 135 blocks: 103 wall bricks and 32 drums.

Each course is filled left to right with bricks of length 0.7, 1.0 or 1.3 (picked 22 / 56 / 22 percent of the time):

- a brick whose end would land within 0.2 of a joint in the course below is lengthened by a quarter brick, so joints stay staggered
- odd courses start with a short brick, as in a running bond (the usual brick pattern where each joint sits over the middle of a brick below)
- openings cut the course into runs before filling, and a lintel spans the opening plus one brick on each side
- `brick_variation` blends every length back toward 1.0; at 0 the wall is a regular running bond

![brick variation off and on](media/structure/final/ruin_final_variation.png)

*Regular running bond vs mixed brick lengths (`brick_variation` 0 and 1), both at `age` 0.*

#### Stability and the collapse schedule

Every block gets a stability score in [0, 1]:

```
stability = 1 - 0.45 * height - 0.35 * (1 - support) - 0.15 * edge + weak + column_bonus
```

- `height`: course index, normalized separately for wall bricks and column drums
- `support`: for wall bricks, the length held up by the course below (`held`) divided by min(brick length, 1); for drums, the number of supporters / 2
- `edge`: 1 when a wall brick has fewer than two neighbors in its course
- `weak`: low-frequency noise in [-0.15, 0.15] keyed on `seed`, so the skyline breaks up in patches
- `column_bonus`: +0.12 for drums

The collapse threshold rises linearly from `collapse_min` at `age` 0 to `collapse_max` at `age` 1, and a block's own `fall_age` is the `age` at which the threshold passes its stability. `cascade` then lowers `fall_age` for blocks that lose their footing first: supporters leave in `fall_age` order, and a block falls as soon as the length still held under it drops below what it needs (half a unit, or 60 percent of its length for short bricks; 20 percent for lintels, which also need two supporters). It repeats until nothing changes, which takes 3 passes on the test wall.

> **`fall_age` does not depend on the current `age`.** Scrubbing `age` only changes how many bricks are down, never which ones fall or in what order.

![Wall colored by fall_age](media/structure/final/ruin_final_fall_age.png)

*The collapse schedule at `age` 0, viewport colored by `fall_age`: black and red bricks fall first, yellow ones in the middle of the shot, green ones last or never. The top courses and wall ends go early; the courses on the ground and the lower column drums stay.*

#### Rubble: Bullet sim

At a given `age`, every block past its `fall_age` is packed (turned into a single rigid piece) and given an outward kick (1.5 to 2.5 units/s perpendicular to its wall, times `rubble_spread`, plus a little sideways drift and a random spin). Houdini's rigid body dynamics (RBD) solver, running the Bullet physics engine, drops them onto a ground plane, with the standing bricks as a concave static collider (bounce 0.1, friction 0.6, air drag 1.0), and the result is read 95 frames after the sim starts.

The sim's start frame is computed from `age`, `seed`, `rubble_spread` and the brick count, so any change re-runs it from scratch instead of reusing a stale cache.

Before the sim, a share of the fallen bricks (`fracture_ratio`, never lintels) is cut into 3 pieces each by the RBD Material Fracture node (Voronoi fracture). Each fragment is its own rigid body with `piece = 100000 + parent_piece * 10 + fragment_index` and `fragment = 1`. At `age` 1 on the test wall, 106 of the 135 blocks fall and 31 of them break, giving 168 rigid bodies on the ground.

![rubble close-up](media/structure/final/ruin_final_rubble.png)

*Rubble close-up at `age` 1: whole bricks and fragments resting on each other after the Bullet settle.*

#### Timeline mode

The default mode gives a settled pile for any single `age`, but neighboring ages are separate sims, so the pile can rearrange between them. With `timeline_mode` on, `age` is keyframed and one sim runs over the whole timeline instead:

- the solver uses emission: `emit_window` passes on only the bricks whose `fall_age` was crossed since the previous frame, so each brick enters the sim exactly once and lands on what is already down
- fallen bricks are moved 1000 units below the ground (`park_fallen`) instead of being deleted from the collider
- air drag drops to 0.2 so pieces fall at a believable speed

<p align="center">
<img src="media/structure/final/ruin_timeline_f050.png" alt="frame 50" width="49%">
<img src="media/structure/final/ruin_timeline_f090.png" alt="frame 90" width="49%">
<br>
<img src="media/structure/final/ruin_timeline_f110.png" alt="frame 110" width="49%">
<img src="media/structure/final/ruin_timeline_f240.png" alt="frame 240" width="49%">
</p>

*Frames 50, 90, 110 and 240 of the timeline-mode shot (`age` about 0.33, 0.60, 0.73, then 1 after settling). Bricks leave the wall one by one at their `fall_age` and land on the pile already down.*

> **Keep a deforming collider's topology constant.** Deleting points from the standing-wall collider as bricks fell made Bullet compute bogus collider velocities that launched pieces into the air. Parking the fallen bricks below the ground fixed it.

#### Weathering and stone color

Edges wear more than faces: an edge mask ramps from 1 on a brick edge to 0 at `erosion_band` away from it. Points are pushed inward along the normal by up to `erosion_depth * age`, scaled by the mask, by how much the face points up (sides still get 30 percent), and by two noises (per-brick chipping and a large-scale pattern, so some bricks decay more).

| `age` = 0 | `age` = 0.75 |
| --- | --- |
| ![weathering at age 0](media/structure/final/ruin_final_weathering_00.png) | ![weathering at age 0.75](media/structure/final/ruin_final_weathering_75.png) |

*Same camera at `age` 0 and 0.75, wireframe on to show the displaced surface. At `age` 0.75 the edges of the remaining bricks and the column top are worn round.*

Stone darkens toward `stain_color` where it is wet or occluded, more so with `age`. `roughness` drops from 0.95 to 0.7 on wet, aged stone, and each block gets a small random brightness offset.

#### Growth field

- `crevice`: 1 at a gap to another block or at the ground, falling to 0 at 0.08 units away
- `ao` (ambient occlusion, how enclosed a point is): the fraction of 32 rays cast over the hemisphere above the surface that hit geometry within 3 units
- `moisture`: `0.6 * (1 - relative height) + 0.4 * ambient occlusion - 0.3 * upward facing`, clamped to [0, 1], so the base, inside corners and rubble are wettest

![Wall colored by moisture](media/structure/final/ruin_final_moisture.png)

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
| `houdini/scene/ruin_demo.hipnc` | Collapse shot: `ruin_structure` in timeline mode with `age` keyed 0 to 1 over frames 1-150, rendered with Karma XPU at 1280x720. The ivy node in `/obj/ruin` follows the wall's `age` through `follow_input_age`; the stage currently imports only the wall |

Timings on the test wall (135 bricks, Performance Monitor in hython): the structure cooks in about 2 s at age 0 and 12-16 s at age 0.5-1, of which the SOP work is 1.7-2.3 s (RBD Material Fracture about 1.2 s, packing the fallen bricks up to 0.8 s) and the rest is the Bullet settle. The `vein_growth_controller` ivy adds 1-5 s on top and does not re-cook the wall. The 240-frame timeline-mode collapse sims in about 6 minutes.

### ruin_structure

Install `houdini/hda/ruin_structure.hdanc`. The HDA has a Help page with the same information as below.

Input 1 (optional): one point per block with these point attributes, written in VEX notation where `v@` marks a vector attribute and `i@` an integer one: `P` (block center), `v@scale` (block size), `i@height` (course index, 0 on the ground) and `i@kind` (0 wall brick, 1 column drum). Missing attributes default to a 1 x 0.5 x 0.5 brick. With nothing connected, the built-in test wall is used.

Parameters:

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

Output: one mesh (standing wall + rubble, no ground) with these point attributes:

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

> **To animate `age`, turn on `timeline_mode` and always play from frame 1.** After changing any Decay parameter, Reset Simulation first.

### Vegetation HDA (Jacky)

_TBD_

### Known limitations

- In the default mode, `age` must be a plain value, not keyframed. The sim's start frame is computed from `age`, so a keyframed `age` makes it change with time, and a cook can take many minutes or give a wrong pile. For stills, delete the keys and type `age` in; for animation, use `timeline_mode`.
- In the default mode, rubble is deterministic for a given `age` but not continuous across `age`. Use `timeline_mode` for an animated `age`; it gives a different, continuous pile for the same `age`.
- In timeline mode a few bricks come to rest on the stumps of the wall instead of the ground. They are supported, not floating, but a very fast `age` curve can leave them stacked higher than a real collapse would.
- Input is block center points. Voxelizing an arbitrary mesh into blocks is not done yet, so a sculpted single mesh does not work.
- Fragments are convex Voronoi cells with flat interior faces; standing bricks do not chip.
- The support rule measures overlap length only, with no torque, so a long brick balanced on one short brick in the middle counts as supported.
- `ruinivycomplete.hdanc` carries its own embedded copy of `ruin_structure`, older than `houdini/hda/ruin_structure.hdanc` (no `timeline_mode`). Install only one of them per session, or Houdini uses whichever definition loads first.

## Post mortem

### Overall

We set out to build one tool where a single `age` slider weathers, collapses and overgrows a stone ruin. That core works: both halves read the same `age`, the structure hands the vegetation a growth field through point attributes, and the result renders in Karma.

The main pivot came in week 2. Houdini Apprentice (the free learning license we use) has no license for Houdini Engine, the plug-in that runs HDAs inside Unreal, so the Unreal Engine front end was dropped on 11/11 and everything moved into Houdini.

Agreeing on the attribute contract in week 1 paid off: each side could build and test against the other's HDA or baked exports without waiting. The cost was that the halves were joined late, and the wall + ivy shot and the collapse shot are still two scenes rather than one continuous shot.

### Anna (structure)

Everything in the core plan works (stability score, cascade, edge weathering, growth field, HDA), along with the week 2-3 items: optional block input, doorway / window / L-corner, stone darkening with `age`, Bullet rubble, irregular layout and fragments. Timeline mode was not planned; it came out of the final week.

Voxelizing an arbitrary input mesh and the root-pressure stretch goal did not make it, because the last week went to the collapse sim. Voxelizing does not affect the current renders, so it may still be added after the rest is finished.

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
