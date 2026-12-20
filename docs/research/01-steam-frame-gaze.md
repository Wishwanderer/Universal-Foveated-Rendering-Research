# 01: What the Steam Frame exposes

Research date: 2026-12-20. Status labels: **Confirmed** (stated in an official or primary source), **Reported** (stated by a third-party project or article), **Open** (not yet verified on hardware).

## Gaze data on a PC

| Path | How a PC app reads gaze | Source | Status |
|---|---|---|---|
| OpenXR | `XR_EXT_eye_gaze_interaction` (Valve's stated eye-tracking extension) | [Steamworks: Custom Engines](https://partner.steamgames.com/doc/steamhardware/steamframe/engines/custom) | Confirmed |
| OpenVR | SteamVR's "eye-tracked foveation centre" (SteamVR 2.15+) | [FoveaXR README](https://github.com/EncidXVII/FoveaXR) | Reported |
| Prerequisite | Turn on eye tracking in the headset's VR settings, then "Share eye tracking data to other apps on this PC" in Steam Link settings | [Steam Community guide (HL:Alyx)](https://steamcommunity.com/sharedfiles/filedetails/?id=3822057317) | Reported |

For a flatscreen mod, the gaze source is whichever runtime the mod talks to. UEVR can use either OpenXR or OpenVR, so both paths matter.

## Foveation extensions Valve lists

Valve recommends these OpenXR extensions on the Frame: `XR_FB_foveation`, `XR_FB_foveation_configuration`, `XR_FB_foveation_vulkan`, `XR_FB_swapchain_update_state`, `XR_META_foveation_eye_tracked`, `XR_META_vulkan_swapchain_create_info` ([Steamworks](https://partner.steamgames.com/doc/steamhardware/steamframe/engines/custom)).

These apply a **fragment density map to the runtime-owned Vulkan swapchain**. They do not help a flatscreen mod, for two reasons:

1. The mod renders the game into the game's own D3D11/D3D12 render targets and copies the result into the swapchain later. The expensive shading has already happened by then.
2. They are Vulkan-only, and most flatscreen mods are D3D.

The [framefov](https://github.com/wakira/framefov) README makes the same point about Valve's `VALVE_fdm_injection` on standalone SteamOS: it only foveates the XR swapchain it owns. **Open:** whether SteamVR offers the FB/META extensions to a PC app that streams to the Frame at all ([PeakXR #225](https://github.com/ThePhaseless/PeakXR/issues/225) flags this as unknown).

## Foveated streaming is not foveated rendering

The Frame's foveated streaming encodes the gaze region at higher quality for the wireless link. It **does not reduce GPU rendering cost** on the PC ([PC Gamer](https://www.pcgamer.com/hardware/vr-hardware/foveated-streaming-genius-tech/)). The PC still renders the full image. Valve says it can be combined with foveated rendering in games that support it.

## Existing tools that already use Frame gaze

| Tool | Approach | Frame gaze | APIs | License |
|---|---|---|---|---|
| [FoveaXR](https://github.com/EncidXVII/FoveaXR) | OpenXR API layer, plus an `openvr_api.dll` proxy for each game; VRS on render targets detected by size | Experimental (OpenXR gaze ext. + SteamVR foveation centre) | D3D11 (NVIDIA RTX only, NVAPI), D3D12 (NV/AMD/Intel); no Vulkan | GPL-3.0+ |
| [vrsfov](https://github.com/wakira/vrsfov) | Vulkan + OpenXR implicit layers, `VK_KHR_fragment_shading_rate` | Yes (Linux/Proton) | Vulkan, plus D3D via DXVK/vkd3d-proton | MIT |
| [framefov](https://github.com/wakira/framefov) | Vulkan implicit layer for native OpenVR games on standalone SteamOS | Yes, via an OpenVR gaze publisher | Vulkan (Turnip) | MIT |
| [Quad-Views-Foveated](https://github.com/mbucchia/Meta-Foveated) | OpenXR layer that emulates `XR_VARJO_quad_views` | Generic OpenXR eye tracking | Only apps that already render quad views | MIT |
| [PimaxMagic4All](https://uploadvr.com/pimaxmagic4all-adds-eye-tracking-to-many-steamvr-games) | Injects Pimax's foveation library into OpenVR games | Any headset that shares gaze | D3D11, NVIDIA only | Needs proprietary Pimax files |
| [vrperfkit](https://www.github.com/fholger/vrperfkit) | `dxgi.dll` proxy, fixed VRS | No (fixed only) | D3D11, NVIDIA only | Open source |

**Takeaway:** someone has already built a "universal" Windows tool that uses Frame gaze (FoveaXR). It is early-access, and its known failure cases (render targets detected by size, deferred renderers, D3D12 targets created early, texture-array submits) are exactly the cases that flatscreen mods tend to hit.
