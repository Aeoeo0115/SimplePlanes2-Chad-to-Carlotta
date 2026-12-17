# Development by feature

[Overview](../README.md) · [Version highlights](CHANGELOG.md)

The Carlotta prototype used one known skeleton. Switching models exposed assumptions about bone orientation, arm length, materials and clothing. Each section follows one of those problems from the first prototype to the current loader.

[Import](#import-and-rig-calibration) · [Motion](#animation-and-vrma) · [IK](#seating-and-ik) · [Physics](#vehicle-reactions-and-spring-physics) · [Rendering](#eyes-and-materials) · [Performance](#performance) · [Installation](#installation-and-recovery)

## Import and rig calibration

The prototype loaded a prepared character with known proportions. The runtime loader reads humanoid mappings from a player-selected VRM and captures the rest pose before animation starts. Using a clean reference pose helps distinguish the model’s original bone orientation from a pose left over by an animation.

The lobby picker replaced the need to edit a model filename in a development configuration. Each session starts with a fresh selection.

## Animation and VRMA

![A VRMA motion triggered on the runway](../media/v0.2.0/VRMA_Forum.gif)

- **Locomotion.** The game supplies the movement state. The avatar follows the corresponding pose when walking, swimming, falling or entering a seat.
- **Face and gaze.** Expression mapping replaced character-specific blendshape indices. Eye motion and head rotation share the turn in supported views. Avoiding a second head rotation keeps the inherited pose from turning too far.
- **Custom motions.** Early experiments used idle timers. The player now starts a motion with F9. Pressing again advances immediately. Finishing a clip returns to idle without starting another clip.

## Seating and IK

The first scale estimate used renderer bounds, which change as a character sits or stands. Locking the reference size stopped pose changes from redefining the avatar’s height. [Live scaling](../README.md#avatar-scale) applies a multiplier to that reference. Each adjustment refreshes the seat, foot alignment and arm-reach targets. Saving updates the shared `InitialFactor` setting for the next import.

![Cockpit tracking and controls](../media/v0.2.0/Cockpit.gif)

| Problem | Change | Remaining limit |
| --- | --- | --- |
| A shorter avatar could sit correctly but miss the controls. | Recalculate seat position, foot placement and arm reach when the rig or scale changes. | A vehicle’s seat and controls may still be too far apart. |
| A wrist could reach a target while fingers curled away from the grip. | Calibrate finger bend directions against the imported hand pose. | Bone placement and finger lengths vary. |
| Aircraft targets gave awkward results on steering wheels. | Use wheel-relative targets for both hands and limit how much the torso can lean to help. | Reaching a target does not guarantee fingertip contact. |

In one scale test, hand targets were within 1 cm of the steering-wheel reference points. That measurement covered target positions only. Verifying visible contact still requires checking the hands in the vehicle.

## Vehicle reactions and spring physics

![Vehicle movement from two angles](../media/v0.2.0/Driving.gif)

### Body movement

The seated pose provides the baseline. Acceleration, braking and cornering add upper-body movement. Later tuning increased the visible response and added displacement on supported secondary bones. The strength of the reaction depends on the rig.

### Hair and clothing

Applying the same spring response on foot and in a moving vehicle caused excessive flapping at speed. Seated clothing now uses the vehicle as its reference frame. Leaving the seat restores on-foot behavior.

Increasing smoothing across every frame made some chains take too long to settle. Later tuning concentrated smoothing around frame gaps and transitions. Broad collision experiments also caused visible jumps on some outfits, so the default approach limits corrections that cannot satisfy the rig’s constraints.

Spring bones can approximate drape and follow-through. They do not provide full mesh collision against every seat, body or garment. Clipping and occasional position jumps remain possible.

## Eyes and materials

The renderer evolved from a character-specific material setup to runtime MToon handling with fallback paths. A test model mapped all ten of its MToon10 materials. Other models can use different outlines, transparency settings or shared textures.

Subsequent eye fixes accounted for texture atlases, where several parts of the face share a single image. If eyes still appear black, try disabling Ambient Occlusion in the game’s graphics settings.

## Performance

Repeated searches for cockpit controls could interrupt otherwise smooth animation. The search now waits longer between unsuccessful attempts and resets when the rig changes. In one local run, the system performed four searches and skipped searches on 7,128 frames.

Later work reduced repeated renderer queries and reused spring collider data. These changes reduce redundant work. The figures above describe one test and do not predict a particular frame rate.

## Installation and recovery

The v0.2.0 installer offered a separate copy for mod conflicts. An interrupted copy could leave players with game data and no executable.

In v0.3.0, a single plugin carries the VRM dependencies, MToon bundle, interface assets and Windows picker. The clean-game ZIP also supplies BepInEx. The picker runs outside Unity and no longer needs PowerShell.

At startup, the plugin creates missing files in versioned folders and keeps existing settings and motions. It reports conflicting files instead of replacing them. See [Installation](../README.md#installation) and [Support](../README.md#support).
