# Ruin Reclamation

A procedural environment-aging tool: given a clean stone ruin and an `age` slider, edges weather, blocks fall, and vines grow into the gaps. Built as Houdini Digital Assets and rendered in Houdini with Karma. (The first plan drove it from Unreal Engine through Houdini Engine; that was dropped on 11/11, see the [post mortem](#post-mortem).)

- Final results: [Final](#final)

- Design doc: [design-doc.md](design-doc.md)
- Course instructions: [instructions.md](instructions.md)

## Milestone #1

### Anna (structure)

#### Progress

- **Week-1 goals: all done.** Blockified test asset, per-block `height` / `support`, stability score, edge weathering.
- **Ahead of plan:**
  - `age`-driven block removal with a cascade pass (blocks whose supporters are gone fall too), noisy skyline, separate normalization for the columns.
  - Rubble: fallen blocks move to the wall base with random offset and rotation (`rubble = 1`) and receive the growth field.
  - Growth field exported for P2: `ao`, `crevice`, `moisture` in [0, 1] plus `piece`, at three ages (`houdini/export/`).
  - Packaged as an HDA (`houdini/hda/ruin_structure.hdanc`) exposing `age`, erosion depth / band, collapse range and seed, so P2 can work from it independently.
- **Blocked:** UE round-trip, pending a Houdini Engine license.
- **Plan change:** because of the above, the P1 column for weeks 2-3 is revised; see the [Timeline](design-doc.md#timeline).

#### Output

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

### Jacky (vegetation)

#### Progress

For Milestone 1, I built a procedural English ivy stem, leaves, and branching leaf veins in Houdini. A single `age` slider animates their growth. Next week I'll work on using cracks in the wall to guide the vine's path and on recursive branching so each new shoot can grow shoots of its own.

#### Output

[![English ivy growing along a curve as leaves emerge near the tip](media/vegetation/m1_vegetation.gif)](media/vegetation/m1_vegetation.mov)

The stem follows an input curve as `age` increases. At `age = 1`, it reaches the end of the curve.

Each leaf has a fixed attachment point on the curve. Its position, `u`, runs from 0 at the base to 1 at the tip and determines when the leaf starts growing. For example, a leaf at `u = 0.4` starts growing at `age = 0.4`. By `age = 0.5`, it has reached its own mature size and its L-system has grown through six generations of vein branching.

**Leaf geometry**

The L-system generates the branching veins, and their tips define the lobed outline of the leaf blade. I apply the same noise to the blade surface and the veins so they bend together. The displacement increases toward the edges, giving the blade a rippled shape.

<img src="media/vegetation/leaf.png" alt="Wireframe of a single ivy leaf showing its lobed outline and branching veins" width="520">

## Milestone #2

### Anna (structure)

#### Progress (updated 11/19)

- Test asset: doorway and window with lintels (a lintel falls when either jamb goes); `wall_type` switches between a straight wall and an L-corner.
- Optional input: block center points replace the built-in layout.
- Stone color ages: `Cd` darkens with `age` where wet or occluded, `roughness` drops where wet.
- Demo scene `houdini/scene/ruin_demo.hipnc`: Karma render with a MaterialX stone material reading `Cd` / `roughness`.
- Physics: each block gets `fall_age`, the `age` at which it leaves the wall (own stability or loss of the blocks under it, whichever comes first). At a given `age`, every block with `fall_age` below it is released into a Bullet RBD sim and settles on the ground, so rubble piles up without interpenetration. This replaces the rule-based rubble placement. The sim re-runs whenever `age`, `seed`, `rubble_spread` or the layout changes (about 1 s on the test asset).
- Next: irregular block layout, voxelizing any input mesh into blocks, Voronoi-fracturing some fallen blocks into 2-3 pieces, integration with P2.

#### Using the HDA (for P2)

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

### Jacky (vegetation)

_TBD_


## Final

<!-- Hero renders pending: re-render after the synced wall + ivy scene is done.
### Results

![Stone ruin overgrown with ivy](media/final/ruin_and_ivy_final_still.png)

![Ivy growing over the ruin](media/final/ruin_and_ivy_final.gif)

*Wall and ivy together: the ruin at `age` 0.44 with the ivy growing over it during the shot. Karma, from `houdini/scene/ruin_vein_combine_dynamic.hipnc`.*
-->

### Demo scenes

| Scene | What it shows |
| --- | --- |
| `houdini/scene/ruin_vein_combine_dynamic.hipnc` | Wall + ivy shot: the ruin is held at one `age` and the ivy grows over the 240-frame shot |
| `houdini/scene/ruin_demo.hipnc` | Collapse shot: `ruin_structure` in timeline mode with `age` keyed 0 to 1, the ivy following the wall's `age` through `follow_input_age` |

HDAs: `houdini/hda/ruin_structure.hdanc` (structure) and `houdini/hda/ruinivycomplete.hdanc` (vegetation).

### Anna (structure)

#### Results

[![Collapse shot in timeline mode](media/structure/final/ruin_timeline_age_0_to_1.gif)](media/structure/final/ruin_timeline_age_0_to_1.mp4)

*Collapse shot in timeline mode: `age` keyed 0 to 1 over 150 frames, then 90 frames of settling. Structure only, Karma XPU at 1280x720. Click for the [mp4](media/structure/final/ruin_timeline_age_0_to_1.mp4).*

The same wall at five ages (default mode, one settled sim per `age`):

| `age` = 0 | `age` = 0.25 | `age` = 0.5 |
| --- | --- | --- |
| ![age 0](media/structure/final/ruin_final_00.png) | ![age 0.25](media/structure/final/ruin_final_25.png) | ![age 0.5](media/structure/final/ruin_final_50.png) |

| `age` = 0.75 | `age` = 1 |
| --- | --- |
| ![age 0.75](media/structure/final/ruin_final_75.png) | ![age 1](media/structure/final/ruin_final_10.png) |

Regular running bond vs mixed brick lengths (`brick_variation` 0 and 1), both at `age` 0:

![brick variation off and on](media/structure/final/ruin_final_variation.png)

Rubble close-up at `age` 1: whole bricks and fragments resting on each other after the Bullet settle.

![rubble close-up](media/structure/final/ruin_final_rubble.png)

<details>
<summary>HDA network (LAYOUT / STABILITY / BUILD BRICKS, COLLAPSE SIM, SURFACES / GROWTH FIELD + COLOR)</summary>

![layout, stability and build bricks](media/structure/final/ruin_final_network_build.png)

![collapse sim](media/structure/final/ruin_final_network_sim.png)

![surfaces and growth field](media/structure/final/ruin_final_network_field.png)

</details>

#### What changed since Milestone 2

- **Irregular brick layout.** Each course is filled left to right with bricks of mixed length (0.7 / 1.0 / 1.3), joints are kept staggered against the course below, and bricks are clipped at the openings. `brick_variation` = 0 gives back the regular running bond.
- **Support by held length.** A brick's support is how much of its length the bricks below hold (`held`), not how many bricks touch it. A brick needs at least half a brick of support to stand; a lintel needs both ends.
- **Collapse schedule.** `cascade` computes `fall_age` for every brick (own stability or loss of support, whichever comes first) and derives `fall` from it, so `fall_age` does not change when `age` moves.
- **Bullet rubble.** At a given `age`, every brick past its `fall_age` is packed, given an outward kick and dropped with the RBD Bullet Solver (ground plane, friction 0.6, drag 1.0) for 96 frames, so rubble piles up without interpenetration. The solver's start frame is computed from `age`, `seed`, `rubble_spread` and the brick count, so any change re-runs the sim from scratch instead of reusing a stale cache.
- **Fragments.** A share of the fallen bricks (`fracture_ratio`) is cut into 3 pieces with RBD Material Fracture before the sim. Each fragment is its own rigid body.
- **Timeline mode.** With `timeline_mode` on, `age` is keyframed and the sim runs once over the whole timeline: each brick enters the Bullet solver on the frame its `fall_age` is crossed and lands on what is already down.
  - `emit_window` drops bricks that had already fallen one frame earlier, so each brick is emitted exactly once.
  - The standing wall is a deforming collider. Fallen bricks are moved 1000 units below the ground (`park_fallen`) instead of deleted: deleting points changes the collider's topology, and Bullet then computes bogus collider velocities that launch pieces.
  - Drag drops to 0.2 so pieces fall at a believable speed.
- **Demo scene.** `houdini/scene/ruin_demo.hipnc` chains `ruin_structure` into Jacky's `vein_growth_controller` and merges wall and ivy for the Karma stage (`/ruin/wall` with the stone material, `/ruin/ivy*` with a flat ivy material).
- **HDA tidy.** The network is grouped into labeled boxes; the sim nodes are named `pack_fallen` / `kick` / `park_fallen` / `drop_sim` / `settle_frame` / `unpack_fallen`.

Timings on the test asset (about 140 bricks): structure alone cooks in 2-3 s per `age` value including the sim; with the ivy HDA attached, about 10 s. In timeline mode the 240-frame collapse sims in about 6 minutes.

#### Interface changes since Milestone 2

New parameters:

| Parameter | Default | Effect |
| --- | --- | --- |
| `brick_variation` | 1 | 0 regular running bond, 1 mixed brick lengths with staggered joints |
| `fracture_ratio` | 0.35 | share of fallen bricks cut into 3 fragments |
| `timeline_mode` | 0 | 0 one settled sim per `age` value; 1 keyframe `age` and play the timeline, bricks fall once at their `fall_age` |

New point attributes on the output (everything from the Milestone 2 table is unchanged):

| Attribute | Range | Use |
| --- | --- | --- |
| `held` | float | length of the brick held from below; what `stability` now uses for support |
| `fragment` | 0/1 | 1 on pieces of a broken brick; they keep the parent brick's `center` and `fall_age` |

Fragments get `piece = 100000 + parent_piece * 10 + fragment_index`, so `piece` stays unique per rigid body.

#### Known limitations

- In the default mode rubble is deterministic for a given `age` but not continuous across `age`: each value is a fresh sim, so a pile can rearrange between two nearby ages. Use `timeline_mode` for an animated `age`; it must be played from frame 1 (Reset Simulation after changing any Decay parameter) and gives a different, continuous pile for the same `age`.
- In timeline mode a few bricks come to rest on the stumps of the wall instead of the ground. They are supported, not floating, but a very fast `age` curve can leave them stacked higher than a real collapse would.
- Input is still block center points. Voxelizing an arbitrary mesh into blocks was cut, so a sculpted single mesh does not work.
- Fragments are convex Voronoi cells with flat interior faces; standing bricks do not chip.
- The support rule measures overlap length only, with no torque, so a long brick balanced on one short brick in the middle counts as supported.
- `ruinivycomplete.hdanc` carries its own embedded copy of `ruin_structure`, older than `houdini/hda/ruin_structure.hdanc` (no `timeline_mode`). Install only one of them per session, or Houdini picks whichever definition loads first.

### Jacky (vegetation)

_TBD_

## Post mortem

### Overall

We set out to build one tool where a single `age` slider weathers, collapses and overgrows a stone ruin. That core works: both halves read the same `age`, the structure hands the vegetation a growth field (`moisture`, `crevice`, `ao`) through point attributes, and the result renders in Karma.

The main pivot came in week 2. Apprentice has no Houdini Engine license, so the Unreal Engine front end was dropped on 11/11 and everything moved into Houdini.

Agreeing on the attribute contract in week 1 paid off: each side could build and test against the other's HDA or baked exports without waiting. The cost was that the halves were joined late, and the final wall + ivy shot and the collapse shot are still two scenes rather than one continuous shot.

### Anna (structure)

- **Done:** everything in the core plan (stability score, cascade, edge weathering, growth field, HDA), plus the week 2-3 items: optional block input, doorway / window / L-corner, stone darkening with `age`, Bullet rubble, irregular layout and fragments. Timeline mode was not planned and came out of the final week.
- **Cut:** voxelizing an arbitrary input mesh, and the root-pressure stretch goal. The last week went to the collapse sim instead.
- **Hardest part:** the timeline-mode sim. Bricks were being launched into the air, and the cause turned out to be the deforming collider changing topology when fallen bricks were deleted; parking them below the ground fixed it.
- **Next time:** I would build toward one combined shot earlier, so the collapse and the ivy growth could be seen together in one render.

### Jacky (vegetation)

_TBD_
