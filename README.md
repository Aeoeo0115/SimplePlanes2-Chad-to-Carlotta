<h1 align="center">Chad Replacement for SimplePlanes 2</h1>
<p align="center">Fly, drive and explore with your own VRM avatar.</p>
<p align="center"><strong>Windows x64</strong> &nbsp; · &nbsp; v0.3.0 test build &nbsp; · &nbsp; VRM 0.x / 1.0 &nbsp; · &nbsp; VRMA</p>

![Four avatars on the runway](media/v0.2.0/SP2_VRM_Lineup.png)

[Releases](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/releases) · [Gameplay](#gameplay) · [Install](#installation) · [Import](#choose-your-pilot) · [Scale](#avatar-scale) · [VRMA](#vrma-motions) · [Help](#support) · [Development](docs/DEVELOPMENT_HISTORY.md)

The [first preview](https://www.simpleplanes.com/Forums/View/2310490/Chad-Replacement) put Carlotta in the pilot’s seat. Now you can choose a compatible humanoid VRM in the lobby and take that same character from the hangar to the cockpit. The mod maps Chad’s animations to the model you choose.

## UI preview - v0.4.0 Test 11

[Download the Test 11 patch](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/raw/main/patches/SP2VRM_v0.4.0_Test11.zip) | [Base installation](#installation)

**Requires an existing installation.** New users should install v0.3.0 first. Close the game, extract the patch outside BepInEx and run `1_Install.bat`. Keep the backup for `3_Restore.bat`. The guide below covers v0.3.0.

- **Lobby and Fly** - Open VRM Settings, browse or select an avatar and click Apply. In Fly, look below Submit Bug Report.
- **Layout** - Expand or collapse VRM, VRMA (Fly only) and Folders in the wider panel.
- **Fit** - Drag Avatar Scale in 0.05 steps. While seated, adjust height and fore/aft by 1 cm per step. Seat offsets save per avatar.
- **Shortcuts** - Press a combination and release all keys to save. Review game binding warnings before overriding.
- **VRMA** - Place .vrma files in SP2VRM/Motions. Play on foot with F9 by default. Bind Stop and Pause in Fly.

Experimental build. In-game feedback is welcome. If the native UI fails to load, the older button layout may appear.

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

Open [GitHub Releases](https://github.com/Aeoeo0115/SimplePlanes2-Chad-to-Carlotta/releases), find **v0.3.0** and expand **Assets**. Choose **one** download for Windows x64. Skip the source code archives.

- **No BepInEx installed** — `SP2VRM_v0.3.0_Vanilla_Test.zip` includes BepInEx 5.4.23.6.
- **Already using BepInEx 5 x64** — `SP2VRM.dll` is all you need.

This is a test build. In-game verification on Windows is still pending. Bring your own VRM models and optional VRMA animations.

Close SimplePlanes 2. In Steam, right-click the game and choose **Manage → Browse local files**. Find the folder containing `SimplePlanes 2.exe`.

### Clean game

Extract the contents of `SP2VRM_v0.3.0_Vanilla_Test.zip` directly into that folder. You should see `winhttp.dll` and the `BepInEx` folder beside `SimplePlanes 2.exe`. If Windows asks to replace existing loader files, stop and check your current setup.

### Existing BepInEx 5 x64

Copy `SP2VRM.dll` into `BepInEx\plugins`. Leave your existing loader in place.

**Upgrading from v0.2.0 or Carlotta?** Move any old `SP2ChadProbe.dll` out of the BepInEx folder first. Keep your settings and motions. If you used the old copy option, install in the game folder you actually launch. A folder containing only game data is incomplete.

### First launch

Start the original game through Steam. If you installed into a separate copy, run that copy’s `SimplePlanes 2.exe` directly. The plugin sets up its runtime, Windows file picker, default settings and motions folder automatically. You can skip the old installer and copy menu.

### Choose your pilot

Click **Import a VRM avatar** at the top right of the lobby. Open your `.vrm` file, wait for the avatar to appear, then choose **Build** or **Fly**. Repeat the import each time you launch the game.

![Lobby import icon, file picker and imported avatar](media/v0.2.0/SP2_VRM_Import_Guide.png)

*If the eyes look black, try turning off Ambient Occlusion (AO) in the game’s graphics settings.*

## Avatar scale

If your pilot sits too high or looks too small, adjust the avatar after it loads. Hold **Ctrl + Alt** and tap one of the keys below.

| Key | Action |
| --- | --- |
| **Page Up** | Increase the scale by 0.1× |
| **Page Down** | Decrease the scale by 0.1× |
| **Home** | Return to 1.0× |
| **End** | Save the current scale for future imports |

The default preset starts at **0.9×** and allows **0.7× to 1.6×**. For example, press **Ctrl + Alt + Page Up** once to go from 0.9× to 1.0×.

Check the seat, feet and hand placement after resizing. The mod recalculates the fit as you adjust. Changes are temporary until you save. **The saved scale applies to all subsequent imports**, including other avatars. The original `.vrm` file stays unchanged.

## VRMA motions

A **.vrm** file is your avatar. A **.vrma** file adds an optional animation.

1. Launch the game once to create the motions folder, then close it.
2. Place one to seven motions in `BepInEx\plugins\SP2VRM\Motions`. Name them `VRMA_01.vrma` through `VRMA_07.vrma`. Empty slots are skipped.
3. Launch the game, import your avatar and enter **Fly**. Stand still on the ground outside the vehicle and press **F9**.

![A custom motion performed on the runway](media/v0.2.0/VRMA_Forum.gif)

**F9 plays one motion.** Press it again during playback to skip ahead. If you let the motion finish, the avatar returns to idle. Your next press starts the next available motion.

## Support

Fit varies with limb length, rigging and vehicle geometry. Hands may miss a grip, clothing can clip through a seat, and complex spring setups can affect frame time.

- **Missing import button?** Check that `BepInEx\plugins\SP2VRM.dll` is in the game folder you launched. Look for `SP2 VRM` in `BepInEx\LogOutput.log`.
- **File picker won’t open?** Check for `BepInEx\plugins\SP2VRM\0.3.0\SP2VRMPicker.exe` and include any log error in your report.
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
