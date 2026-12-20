# Feasibility report: Steam Frame foveated rendering for flatscreen VR mods

_Date: 2026-12-20. Supporting notes: [01 Steam Frame gaze](research/01-steam-frame-gaze.md), [02 API techniques](research/02-graphics-api-techniques.md), [03 Universal vs per-title](research/03-universal-vs-per-title.md)._

## Summary

1. **Gaze is reachable.** On a PC, Steam Frame gaze is available through OpenXR `XR_EXT_eye_gaze_interaction` and, as reported, SteamVR's OpenVR foveation centre (2.15+), once eye-tracking sharing is enabled in Steam Link. It hasn't been verified on hardware here yet.
2. **Valve's built-in foveation won't help.** Foveated streaming saves bandwidth, not GPU time, and Valve's FB/META foveation extensions act on a Vulkan swapchain that flatscreen D3D mods only copy into.
3. **The working technique is VRS injection.** It works well on D3D12 and Vulkan across NVIDIA, AMD and Intel. On D3D11 it is **NVIDIA-only** (NVAPI), and that gap is the biggest constraint for many flatscreen mods.
4. **A universal hook already exists.** [FoveaXR](https://github.com/EncidXVII/FoveaXR) (GPL, early access) hooks OpenXR and OpenVR games with Frame gaze. Its weak spots (detecting render targets by size, eye-sequential rendering, deferred renderers) are exactly what flatscreen mods do.
5. **Recommendation:** don't build a new universal hook. Build a **shared foveation core plus a thin adapter for each source-available mod**, starting with a **UEVR adapter**, because UEVR is open source, has a plugin API, and covers hundreds of UE4/UE5 games.

## Scope decision (2026-12-20)

This project targets **source-available mods only**. Closed-source mods (R.E.A.L., VorpX and others) are out of scope, so there is no generic API hook and no heuristic render-target detection. Every adapter is a code integration that knows the eye index, the scene targets and the post-processing boundary exactly. Candidate mods to verify: UEVR (Unreal), REFramework (RE Engine), and open-source Unity/BepInEx VR mods.

## Answers to the original questions

**How hard is a universal hook for the Steam Frame only?** Limiting it to the Frame only simplifies the gaze source. The difficulty lies on the rendering side (which targets, which eye, which passes), and that is the same for every headset. It is feasible, and someone has done it, but quality across flatscreen mods will be inconsistent.

**Is per-title work with mod source more straightforward?** Yes, clearly. The mod knows which eye it is rendering, where the scene passes end and post-processing begins, and the pre-upscale resolution. Those are the three things a universal hook has to guess.

## Proposed proof-of-concept roadmap

| Phase | Goal | Done when |
|---|---|---|
| 0. Baseline | Confirm gaze reaches the PC. Try FoveaXR with a UEVR game on the Frame | A log of gaze values; a note on FoveaXR's result for that game (savings, artifacts or nothing) |
| 1. Gaze probe | A tiny OpenXR/OpenVR console app that prints Frame gaze | Gaze moves correctly per eye at full rate |
| 2. UEVR fixed VRS (D3D12) | A UEVR plugin applies a fixed centre-weighted rate image to scene passes only | A measurable drop in GPU frame time (via SteamVR frame timing or PresentMon) with no UI or post-processing artifacts |
| 3. UEVR gaze VRS | Feed gaze into the rate image per eye, in all three UEVR render modes | The sharp region follows the eyes; no visible ring with TAA/DLSS on Medium |
| 4. D3D11 path | NVAPI VRS for D3D11 UE4 titles (NVIDIA only) | Same as phase 3 on a D3D11 title |
| 5. Second adapter | Pull the shared core out of the UEVR code and add a second source-available mod (e.g. REFramework) | Both adapters share one core with no duplicated foveation logic |
| 6. Per-title tuning | Optional per-game presets inside each adapter (rate strength, pass exclusions) | Presets for 3 to 5 titles |

## Working with agents on this

- **The cloud agents have no GPU or headset.** Agents can write, build-check and review the code here, but every test has to run on your Windows PC with the Frame. Remote Control sessions on your PC can build and run it for you.
- **Give agents evidence they can read.** That means RenderDoc captures, PresentMon/SteamVR timing CSVs, mirror-window screenshots and logs. Agents can't judge what the image looks like in the headset, so you are the visual check.
- **Licensing:** FoveaXR is GPL-3.0. Copying its code makes your project GPL too. UEVR's licence should be checked before you plan to distribute a plugin.

## Open questions to verify on hardware

- Does SteamVR expose `XR_EXT_eye_gaze_interaction` and the OpenVR foveation centre to a PC app when streaming to the Frame? What latency and rate does it have?
- What hardware will you test on? Your GPU vendor decides whether D3D11 is in scope.
- How do UEVR's render targets and its Native Stereo double-wide or array layout interact with a per-eye rate image?
