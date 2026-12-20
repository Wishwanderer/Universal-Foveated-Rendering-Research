# 02: Foveation techniques for each graphics API

## Variable Rate Shading (VRS): the practical technique

VRS lets a rate image (one texel per 8x8 to 16x16 screen tile) tell the GPU to shade a tile once per 1x1, 2x2 or 4x4 pixels. A hook can attach a gaze-centred rate image to selected render passes **without changing the game's shaders**, which is why every injector in [01](01-steam-frame-gaze.md) uses it.

| API | Mechanism | GPU support | Injectability |
|---|---|---|---|
| D3D12 | VRS Tier 2: `RSSetShadingRateImage` on `ID3D12GraphicsCommandList5` | NVIDIA RTX 20+, AMD RX 6000+, Intel Arc | Good. Hook the command list and set the image before draws into eye render targets |
| Vulkan | `VK_KHR_fragment_shading_rate` attachment on render passes / dynamic rendering | Same hardware generation; driver dependent | Good, using a standard implicit layer ([vrsfov](https://github.com/wakira/vrsfov) is a reference) |
| D3D11 | No core VRS. NVIDIA only, through NVAPI (`NvAPI_D3D11_RSSetShadingRateResourceView` and related calls) | **NVIDIA RTX 20+ / GTX 16 only** | Works on NVIDIA. **No equivalent on AMD/Intel.** Fallback is radial density masking (stencil out a checkerboard at the edges and reconstruct it), which is far more invasive |

## Alternatives, and why they rank lower for flatscreen mods

- **Quad views / multi-resolution insets:** renders an extra high-resolution inset per eye. It needs the renderer to produce four views, so the mod itself would have to implement it (UEVR could in theory, using its own stereo pipeline). It costs extra draw-call overhead and is incompatible with injection from outside.
- **Fragment density maps (Vulkan / Valve's injection):** applies only to the Vulkan swapchain the runtime owns, so it is useless for D3D flatscreen mods (see 01).
- **Foveated upscaling (DLSS/FSR with a gaze-weighted input):** an interesting research direction ([open-shaders PR](https://github.com/alandtse/open-shaders/pull/1066), [SkyrimUpscaler-EyeTracked](https://github.com/huntergcook/SkyrimUpscaler-EyeTracked)), but it is engine-specific.

## Where flatscreen mods break a VRS injector

1. **Finding the eye render targets.** Native VR games render at the HMD's recommended size, so detecting targets by size works. Flatscreen mods render at the *game's* internal resolution, which is often the same as the size of the G-buffer, post-processing and UI targets. A hook based on size can't tell them apart.
2. **Knowing which eye is being drawn.** UEVR's Synchronized Sequential and AFR modes, and Luke Ross's alternate-eye approach, render one eye per pass into the *same* targets. The gaze offset has to switch per eye, and only the mod knows which eye is current.
3. **Passes that shouldn't be foveated.** Lowering the shading rate on screen-space passes (SSAO, SSR, TAA resolve, bloom) or on UI creates artifacts. TAA/DLSS also amplify ring-edge shimmer ([FoveaXR limitations](https://github.com/EncidXVII/FoveaXR)).
4. **Upscalers.** If DLSS/FSR runs, the eye render target is lower resolution than the output and may be jittered, so the rate image has to be built in pre-upscale coordinates.
5. **Anti-cheat.** Any injection is blocked. This is out of scope.
