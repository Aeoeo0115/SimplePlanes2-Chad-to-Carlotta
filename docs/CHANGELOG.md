# Version highlights

[Overview](../README.md) · [Development by feature](DEVELOPMENT_HISTORY.md) · [Published builds](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/releases)

## v0.3.0 · Simplified installation · Pre-release

- Install one DLL with BepInEx 5 x64 or extract the complete ZIP into a clean game.
- Create the runtime, picker, default configuration and motions folder on first launch.
- Open the Windows file picker in a separate process without PowerShell.
- Preserve existing settings and motions. Restore missing packaged files at startup.
- Move the old `SP2ChadProbe.dll` outside BepInEx before upgrading.

## v0.2.0 · VRM loader · Test build

| Area | What changed |
| --- | --- |
| Avatar import | Select a compatible VRM 0.x or 1.0 model in the lobby each session. |
| Animation | Reuse the game’s movement states and map blinking and gaze to supported rigs. |
| VRMA | Press F9 to play or advance through up to seven optional motions. |
| [Avatar scale](../README.md#avatar-scale) | Resize in 0.1× steps and optionally save a shared starting scale. |
| Seating and IK | Refit the seat and limbs for different proportions. Calibrate finger curl and steering-wheel grips. |
| Vehicle motion | Add fore-aft and lateral reactions with extra movement on supported secondary bones. |
| Hair and clothing | Separate seated drape from on-foot spring motion. |
| Rendering | Improve MToon material handling and eye textures that share an atlas. |
| Performance | Reduce repeated control searches and reuse spring collision data. |
| Installation | Scan for conflicts, create a separate copy when needed and open the motions folder from the launcher. |

## v0.1 · Carlotta preview

The [original demonstration](https://www.simpleplanes.com/Forums/View/2310490/Chad-Replacement) used a single character to test animation mapping, cockpit controls, gaze, vehicle reactions and secondary motion.

The [development notes](DEVELOPMENT_HISTORY.md) explain how those systems were adapted for other avatars.
