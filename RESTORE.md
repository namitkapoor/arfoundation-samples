# Restoring this project

This fork of `Unity-Technologies/arfoundation-samples` was extended for Quest 3
passthrough and spatial anchor work. Large vendored dependencies are **not**
committed — the sections below record exactly what to re-import.

## Environment

- Unity **2022.3.10f1**
- Target: Meta Quest 3, Android, URP

## Not in this repo

| Path | What it is | How to restore |
| --- | --- | --- |
| `Assets/Oculus/` | Meta Oculus Integration SDK, OVRPlugin wrapper version **1.89.0** (~919 MB). Not committed — Meta's license restricts redistribution. | Import the matching Oculus Integration release, or migrate to the `com.meta.xr.sdk.*` UPM packages, which superseded it. |
| `Assets/UnityXRContent/` | Unity XR simulation sample content (~55 MB), imported by the `xr-sim-environments` package. | Reimports itself once the package below resolves. |
| `ContentPackages/com.unity.xr-content.xr-sim-environments-1.0.0.tgz` | Local tarball that `Packages/manifest.json` references by relative path. Excluded by the existing `com.*` ignore rule. | Re-download from Unity, or drop the `xr-sim-environments` entry from `manifest.json` if the simulation environments aren't needed. |

Everything else the project depends on is pinned in `Packages/manifest.json`.

## What is committed

- `Assets/Scripts/TogglePassthrough.cs` — passthrough toggle
- `Assets/Scenes/Anchors/AnchorsV2.unity` — spatial anchors scene
  (an earlier `Anchors 1.unity` lives on the `stash-anchors-wip` branch)
- `Assets/Plugins/Android/AndroidManifest.xml` — Quest passthrough permissions
- `Assets/Rendering/`, `Assets/UniversalRenderPipelineGlobalSettings.asset` — URP setup
- `Assets/Resources/` — Oculus runtime settings
- `Assets/XR/` — OpenXR and Oculus loader/settings
- `ProjectSettings/` — build, graphics, quality, and Burst AOT settings
