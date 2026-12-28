# Lexicon: games and 3D

Seed vocabulary. Match on meaning, not on the exact phrase.

## Light and rendering

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| light bounces and fills the room, colors spill onto walls | global illumination (GI), color bleeding | indirect light; not the sun itself |
| the sun | directional light | parallel rays from one direction |
| a bulb, a torch, a flashlight | point light, spot light | radiates all ways, or in a cone |
| sunbeams through the window, light in dust | volumetric lighting, god rays | light scattering in air; not GI |
| bright things glow at the edges | bloom | a post effect; not a light source |
| the material itself glows | emissive material | may not light its surroundings without GI |
| dark in corners and creases | ambient occlusion (AO) | soft contact darkening |
| light computed ahead of time | baked lighting, lightmaps | cheap at runtime, static |
| real reflections in puddles | reflection probes, screen-space reflections, ray tracing | roughly rising cost and accuracy, in that order |
| looks real under any light | physically based rendering (PBR) | roughness and metalness materials |
| cartoon look, hard shadow bands | cel shading, toon shading | often paired with outlines |
| skin or wax lets light through | subsurface scattering | not plain transparency |
| the sky lights the scene | skybox, image-based lighting (HDRI) | the skybox alone is only a backdrop |
| foggy distance | distance fog | also hides the draw distance |
| film look, color mood | color grading, LUT | applied after rendering |

## Feel and control

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| it feels good to do things | game feel, juice | layered feedback on every action |
| tiny freeze when you land a hit | hit stop | a few frames; sells impact |
| the screen shakes | screen shake, camera shake | offer a setting to reduce it |
| stretchy, bouncy characters | squash and stretch | deforms while keeping volume |
| jump still works just after the ledge | coyote time | forgiveness after leaving ground |
| pressed jump slightly early and it still works | input buffering | forgiveness before landing |
| hold longer to jump higher | variable jump height | |
| wind-up before the attack | anticipation, telegraphing | telegraph is for enemies the player must read |
| can't be hit for a moment | invincibility frames (i-frames) | |
| aim gets a little help | aim assist | |

## Camera and movement

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| camera behind the shoulder | third-person, over-the-shoulder camera | |
| looking down at an angle, no perspective | isometric view | strictly a projection; often used loosely for any angled top-down view |
| camera lags and catches up smoothly | camera damping, smooth follow | |
| background layers move slower | parallax scrolling | fakes depth in 2D |
| character finds its own way | pathfinding, navmesh | A* is a common algorithm for it |
| body reacts limp when it falls | ragdoll physics | |
| feet land properly on stairs | inverse kinematics (IK) | adjusts a pose to reach a target |
| walk blends into run | blend tree, animation blending | |

## Systems and structure

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| what the player does over and over | core loop | the first thing to prove |
| different map each time | procedural generation | |
| die and restart, everything resets | permadeath, roguelike | |
| die but keep some upgrades | meta-progression, roguelite | |
| gets harder as you improve | difficulty curve | |
| game quietly adjusts to the player | dynamic difficulty adjustment | |
| map opens as you gain abilities | metroidvania, ability gating | |
| random rewards with odds | loot table, drop rate | |
| money comes in and gets spent | economy, sources and sinks | |
| the world tells the story, no text | environmental storytelling | |
| blocky test level before art | greybox, blockout | proves layout cheaply |
| enemies switch between patrol and chase | finite state machine, behavior tree | |

## Performance and online

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| far things get simpler | level of detail (LOD) | |
| don't draw what you can't see | frustum culling, occlusion culling | off screen, or hidden behind something |
| thousands of the same tree | GPU instancing | |
| reuse bullets instead of making new ones | object pooling | avoids allocation spikes |
| world loads as you walk | level streaming | |
| small freezes | hitching, frame pacing | not the same as low average FPS |
| server decides what's true | authoritative server | main defense against cheating |
| moves right away despite lag | client-side prediction, reconciliation | |
| fighting-game online that feels local | rollback netcode | |
