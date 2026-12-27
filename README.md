<h1 align="center">Chad Replacement for SimplePlanes 2</h1>
<p align="center">Fly, drive and explore with your own VRM avatar.</p>
<p align="center"><strong>Windows x64</strong> &nbsp; · &nbsp; v0.4.0 Test 11 &nbsp; · &nbsp; VRM 0.x / 1.0 &nbsp; · &nbsp; VRMA</p>

![Four avatars on the runway](media/v0.2.0/SP2_VRM_Lineup.png)

[Download](#download-v040-test-11) · [Older releases](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/releases) · [Gameplay](#gameplay) · [Install](#installation) · [Import](#choose-your-pilot) · [Scale](#avatar-scale) · [VRMA](#vrma-motions) · [Help](#support) · [Development](docs/DEVELOPMENT_HISTORY.md)

The [first preview](https://www.simpleplanes.com/Forums/View/2310490/Chad-Replacement) put Carlotta in the pilot’s seat. Now you can choose a compatible humanoid VRM in the lobby and take that same character from the hangar to the cockpit. The mod maps Chad’s animations to the model you choose.

## Download v0.4.0 Test 11

**Full installation for Windows x64.** No previous SP2VRM version required. Choose one ZIP.

- [Clean game - includes BepInEx 5.4.23.6](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/raw/main/downloads/Test11/SP2VRM_v0.4.0_Test11_Vanilla.zip)
- [Existing BepInEx 5 x64 - plugin only](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/raw/main/downloads/Test11/SP2VRM_v0.4.0_Test11_BepInEx5.zip)

[Installation](#installation) · [Older releases](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/releases)

## Gameplay

| Aircraft | Ground vehicles |
| :---: | :---: |
| ![Pilot from three angles](media/v0.2.0/SP2_VRM_Cockpit.png) | ![Driver from three angles](media/v0.2.0/SP2_VRM_Driving.png) |

### In the cockpit

Seat fitting accounts for body proportions. Inverse kinematics (IK) adjusts arm reach and hand placement as the controls move. In supported camera views, the eyes and head follow the camera.

![Head tracking on the left and control movement on the right](media/v0.2.0/Cockpit.gif)

### Behind the wheel

Watch the driver shift back under acceleration and lean forward when braking. Steering uses separate targets for each hand. Hair and clothing respond to movement on models with suitable spring bones.

![Driver reactions seen from the side and through the windshield](media/v0.2.0/Driving.gif)

### On foot, in the water and in free fall

The avatar follows the game’s movement states. The same rig handles running, swimming and falling.

![Running, swimming and falling side by side](media/v0.2.0/Movement.gif)

*The three gameplay clips above show the original Carlotta build. The lineup and vehicle montages are AI-edited promotional images.*

## Installation

1. Close SimplePlanes 2. In Steam select **Manage → Browse local files**.
2. Choose the clean game ZIP if you have no loader. If you already run BepInEx 5 x64, choose the plugin ZIP. If another loader is installed, check compatibility first.
3. Extract the ZIP contents beside `SimplePlanes 2.exe`. Check for `BepInEx\plugins\SP2VRM.dll`. On a clean game you should also see `winhttp.dll` beside the executable. Never overwrite an existing loader.
4. Launch the game normally. Bring your own VRM avatar and optional motions.

**Updating?** Back up the old SP2VRM.dll outside BepInEx and replace it with the plugin ZIP version. Move any legacy SP2ChadProbe.dll outside BepInEx. Keep your settings and motions.

Experimental build. Windows gameplay testing is pending.

### Choose your pilot

Open **VRM Settings** at the top right of the lobby or below **Submit Bug Report** in Fly. Browse for a VRM or select an avatar and click **Apply**. Click the VRM, VRMA (Fly only) and Folders headers to expand or collapse them.

![Lobby import icon, file picker and imported avatar](media/v0.2.0/SP2_VRM_Import_Guide.png)

*If the eyes look black, try turning off Ambient Occlusion (AO) in the game’s graphics settings.*

## Avatar scale

In Fly, drag **Avatar Scale** in 0.05 steps. While seated, adjust **Seat Height** and **Seat Fore/Aft** by up to 15 cm each way in 1 cm steps. Changes save automatically. Seat offsets are stored per avatar.

Click a Shortcut slot, press a combination and release all keys to save. Review any game binding warnings. Seat controls only work while seated.

## VRMA motions

1. Open **Folders → VRMA Folder** and add your own `.vrma` files. Files use natural filename order. No renaming required.
2. In Fly, stand still on foot. Expand **VRMA**, select a motion and use Play (default **F9**).
3. Choose playback speed, looping and order. Bind Stop and Pause as needed. In Sequential mode, press Play again to advance.

![A custom motion performed on the runway](media/v0.2.0/VRMA_Forum.gif)

## Support

Fit varies with limb length, rigging and vehicle geometry. Hands may miss a grip, clothing can clip through a seat, and complex spring setups can affect frame time.

- **Missing VRM Settings?** Check that `BepInEx\plugins\SP2VRM.dll` is in the game folder you launched. Look for `SP2 VRM` in `BepInEx\LogOutput.log`.
- **File picker won’t open?** The bundled picker still uses its original runtime folder. Check for `BepInEx\plugins\SP2VRM\0.3.0\SP2VRMPicker.exe` and include any log error in your report.
- **Missing runtime files?** Restart the game to recreate missing files. If the log reports a conflict, back up the named file before moving it aside.
- **Disable the mod** by closing the game and moving `SP2VRM.dll` outside BepInEx. Keep the loader if other mods use it.

When reporting a problem, include the model, vehicle, game mode, steps to reproduce and whether you used Steam or the local copy. Share a screenshot or relevant lines from `BepInEx\LogOutput.log` after removing personal paths.

## Development

[Version highlights](docs/CHANGELOG.md) cover the move from the Carlotta prototype to the VRM loader. For a closer look, pick a topic below.

| Area | What changed |
| --- | --- |
| [Animation](docs/DEVELOPMENT_HISTORY.md#animation-and-vrma) | Native movement, expressions, gaze and manual VRMA playback |
| [Seating and IK](docs/DEVELOPMENT_HISTORY.md#seating-and-ik) | Seat alignment, arm reach, finger curl and steering grips |
| [Physics](docs/DEVELOPMENT_HISTORY.md#vehicle-reactions-and-spring-physics) | Acceleration, braking, hair and clothing in moving vehicles |
| [Rendering](docs/DEVELOPMENT_HISTORY.md#eyes-and-materials) | MToon materials, eye textures and transparency |
| [Performance](docs/DEVELOPMENT_HISTORY.md#performance) | Control searches, renderer queries and collider caching |

---

Unofficial, non-commercial fan project. Unaffiliated with Jundroo or Kuro Games. Models and motions are supplied by the player. Please respect each creator’s terms.

