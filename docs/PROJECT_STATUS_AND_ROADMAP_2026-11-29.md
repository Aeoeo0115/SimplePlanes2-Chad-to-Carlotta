# Runtime VRM/VRMA Development Status and Roadmap — November 29, 2026

> **Status:** Internal experimental build, through **Fix23-L**. This document summarizes developer-provided test results and logs, not a public release or universal VRM compatibility guarantee. The public repository contains documentation only: no private C# source, compiled game/plugin binaries, third-party character assets, or raw user logs.

## 1. What works today

| Subsystem | Observed status | Important qualification |
|---|---|---|
| Runtime VRM import | **Working on multiple tested VRM 0.x and VRM 1.0 avatars** | Not all models or materials are compatible. Import success does not imply full animation/physics fidelity. |
| Native pose retargeting | **Working on multiple tested avatars** | Source rig and imported avatar remain separate; proportion and seat adjustment may be required. |
| VRMA playback | **Multiple previously untested VRMA clips played successfully with multiple VRMs** | Cross-model elbow/knee direction, rest pose and animation interference still warrant automated regression tests. |
| Cockpit joystick and throttle | **Arm targeting and improved finger gripping observed** | Some visual palm offsets remain; actual finger-to-mesh contact is not fully solved. |
| Hand/finger orientation | **Earlier right-hand outward-curl regression resolved on the 987 test model; another previously working VRM also passed** | The intended implementation uses anatomical orientation inference rather than a file-name-specific exception. Broader test coverage remains necessary. |
| Vehicle steering wheel | **Two-hand arm IK implemented** | Grip width and contact look unnatural on some avatar/vehicle combinations; wheel IK deliberately does not claim finger curling. |
| SpringBone and weighted torso motion | **Motion observed on tested hair, clothing and eligible torso bones** | A VRM without eligible spring chains, weight-driven bones or blendshapes cannot be guaranteed artificial motion. |
| Rendering/materials | **Functional on tested imports with material fallback/MToon experiments** | Some VRM 0.x/1.0 differences, shader details and visual accuracy remain open. |
| Diagnostics and rollback | **Available through reversible PowerShell/BAT patch procedures and hash checks** | Each installation/test is local to the user's game; there is no continuous automated release pipeline. |

The latest cross-model informal tests involved avatars referred to as **Carlotta, 987, 244, carte, camel and sop2**, together with several VRMA clips. These results are encouraging, but do not amount to an exhaustive compatibility matrix.

## 2. Internal Fix23 patch sequence

The patch labels below denote development increments, **not public GitHub releases**.

| Patch | Purpose | Result / caveat |
|---|---|---|
| **A** | General imported-avatar seating and finger-rig diagnostics | Revealed missing/incorrect finger mappings on an alternate VRM. |
| **B** | Resolve finger hierarchy and imported-avatar joystick/throttle motion | Arm motion recovered; right-hand curl direction still needed correction. An initial compilation error was corrected before successful installation. |
| **C** | Anatomical hand-palm/finger direction calibration | Right-hand inward curl improved for 987; previously working VRM remained functional in user testing. |
| **D** | Inspect elbow/knee bend directions during VRMA playback; optional guarded auto-correction | `Inspect` was the conservative default; full automatic correction is not considered broadly proven. |
| **E** | Capture pristine imported rest pose before runtime animation influences it | Addressed pose-reference inconsistency without hard-coding 987. |
| **F–G** | Detect eligible chest/torso spring behavior from mesh skin weights and geometry, including VRM 1.0 single-joint spring handling | Helps models with eligible bones; cannot create absent geometry or guaranteed morph channels. |
| **H** | Stronger motion range and frame-to-frame spring interpolation | Increased apparent motion but produced excessively slow recovery/floating in some cases. |
| **I (R3)** | Make ordinary motion responsive again; retain hitch/transition-only smoothing and morph audit | Corrected the global interpolation policy; installation ancestor/hash checks needed several iterations. |
| **J** | Increase imported spring-link budget to **512** plus **8** reserved extra chest links | Larger chain sets can be mapped without the old low capacity limit. |
| **K** | Experimental automatic anatomical collision proxies and enhanced hair/skirt return | Regressed into new flicker/position jumps on multiple avatars; both options were subsequently disabled. |
| **L** | Force K's two experimental options off, reject unresolvable metadata collision projections, audit angular discontinuity | **Successfully installed and logged**; the 244 clothing position-jump issue persists, so root cause is not yet fixed. |

## 3. Fix23-L: verified evidence and interpretation

An in-game log for imported **`2446869014792586009.vrm`** shows:

- Installation and plugin-hash checks passed; **`ContactMode=Apply`** was active.
- K-generated colliders and K global return boosting were **forced off**.
- Metadata was identified as **VRM 1.0**, with **69/69** spring roots matched, **294** total mapped links, **0** links skipped due to capacity, and **26** usable author-defined colliders.
- Link categories were logged as **37 hair, 0 skirt, 0 sleeve, 2 bust, 255 other**. These are *runtime classification labels*, not proof that the mesh has no skirt/sleeve motion. Classification coverage deserves attention.
- Across the reported sample: **1,900** attempted collider contacts, **1,600** infeasible contact corrections rejected in Fix23-L Apply mode, and **300** feasible corrections. Thus rejection alone did not eliminate the visible issue.
- The sampled angular-continuity audit recorded **90,676** significant rotation comparisons, **18,472** direction reversals, **9,302** single-frame changes above **8°**, and a **36°** peak step. The audit selects roughly one quarter of links; counts are *bone observations, not visible flicker events*. They do not by themselves establish causality.
- **0** scale resets and **2** frame-gap events were reported by approximately ten seconds of spring operation.
- Per-window CPU frame measurements were **15.80 ms** (first five seconds), **12.66 ms** (next five seconds), and **15.39 ms** (following five seconds). The middle window reported **zero frames above 33 ms**. Some isolated long frames did occur in the first and third windows, so performance problems and animation discontinuity must remain separate hypotheses.

**Current leading hypothesis (not proven):** A per-link spring output can move from one side of its rest-pose angular cone to the other in one frame; the existing rest-relative angle cap is not a frame-to-frame angular-speed cap. This may look like garment mesh position jumping. Other writers (VRMA or pose-copy ordering), collider interactions, and skin-weight/chain classification remain possible contributors.

The current evidence **does not** justify claiming that all 244 flicker is a GPU frame-rate issue, a model import failure, or missing clothing geometry.

## 4. Priority roadmap

### P0 — Resolve 244 clothing position jumps without degrading other avatars

1. **Create Fix23-M in diagnostic-first form.** Log the top offending spring links, hierarchy paths, affected region, input animation/rest rotation versus spring output, previous/next angular displacement and time, collision contact, cone clamp and any competing transform writer. Keep this first phase read-only.
2. Reproduce the same action in **Fix23-L `Inspect` versus `Apply`** and in Fix23-M read-only mode. Correlate logged spikes with a short video or timestamp of the visible jump.
3. If a spring-origin discontinuity is demonstrated, add an optional **anomaly-only angular slew limiter**; expose **`Off / Inspect / Apply`**. Avoid continuous smoothing across all bones because that previously delayed gravity recovery.
4. Validate on **244, Carlotta, 987, carte, camel and sop2** with both seated and on-foot motion and representative VRMA clips. Explicitly check joystick, throttle, steering wheel, fingers, seated drape and morph behavior for regressions.
5. Preserve rollback and checksum-gated installation; never silently overwrite an unrecognized plugin DLL.

**Acceptance criteria:** The visibly reproduced 244 clothing jumps decrease or disappear in the same test scene, without reintroducing Carlotta flicker, delayed recovery or broken VRMA/IK. Log counts alone are insufficient.

### P1 — Improve spring response and compatibility

- Diagnose **slow hair/clothing recovery** after motion or jumping (reported on Carlotta, 244 and others). Compare author metadata, gravity/rest frames, damping, initialization and chain lengths before changing global forces. Do not reintroduce the global K return boost or full-time H smoothing.
- Investigate **VRM 0.x versus 1.0 secondary-motion and torso compatibility**. Distinguish SpringBone motion, skin-weight-driven movement and blendshape morphing; missing author-provided controls cannot be assumed to exist. Reports: 987/camel lacked visible torso morph, sop2 looked asymmetric/rigid, and some models moved stiffly.
- Improve **automatic seat/pelvis positioning and vehicle steering-wheel grip width** using avatar proportions and measured control geometry. Preserve currently working airplane joystick/throttle positioning.
- Add a test matrix of rig mapping and motion behavior for diverse VRMs rather than per-filename assumptions.

### P2 — Harden general animation and runtime usability

- Determine when VRMA and spring/pose writers touch the same imported transforms; explicitly order execution or isolate ownership if interference is demonstrated.
- Expand anatomically grounded **elbow/knee direction validation** beyond read-only inspection only after repeated evidence; retain safe fallback and clear opt-in settings.
- Improve persistent VRM selection/loading, lifecycle through Main Menu / Build / Fly / re-seat, and remove limitations of the experimental temporary preview only after safe lifecycle tests.
- Continue shader/material and VRM 0.x/1.0 expression-compatibility work. **New F6 expression-cycling changes are deferred** for now, per current testing priority.
- Profile frame spikes separately from bone movement artifacts; track main-thread, GC, shader or import effects with suitable reproducible captures.

### P3 — Distribution, verification and documentation

- Build an automated smoke-test checklist (import, VRMA, fingers, cockpit and vehicle IK, seat transforms, spring links, morph availability, scene transitions and rollback).
- Separate private implementation/source artifacts from public English documentation and demonstrations; avoid redistribution of character/game assets.
- Maintain an internal tested-version manifest with game version, config, DLL hash, source hash, backup-chain status and log timestamp.
- Update public README, changelog and this roadmap **only after** a new test state is confirmed. Do not call the current internal build a stable public release.

## 5. Explicitly out of scope for the next patch

- Fixing hair through faces, skirts through legs, or other mesh-mesh intersections by generating new collision geometry.
- Model-name-specific hard-coded workarounds for 244, 987 or Carlotta.
- Enabling globally stronger return forces or continuous interpolation without comparative testing.
- Releasing proprietary VRM/VRMA assets, game assemblies, private C# source or plugin binaries to this public repository.

## 6. Release readiness

**Current classification:** *Experimental / internally tested*. Existing imported-model and VRMA successes are real test observations, but 244 discontinuities, recovery, seat/vehicle IK variation, cross-model morph differences and incomplete lifecycle verification prevent a general-purpose stable release claim.

**Recommended next milestone:** Fix23-M **read-only discontinuity attribution**, followed by a separately switchable candidate fix and multi-avatar A/B validation.
