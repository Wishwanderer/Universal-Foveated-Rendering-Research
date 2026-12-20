# 03: Universal hook vs per-title integration

## The three layers a solution can sit at

| Layer | Example | Knows eye index? | Knows the right passes? | Covers closed-source mods? |
|---|---|---|---|---|
| A. Universal API hook (DXGI/D3D/Vulkan layer + runtime layer) | FoveaXR, vrperfkit | No, it has to infer | No, it uses heuristics | **Yes** |
| B. Universal hook + per-title config profiles | A, plus a JSON profile per game (target sizes/formats, pass filters, eye-order hints) | Partly, from config | Partly, from config | Yes |
| C. Integration inside the mod (source available) | A UEVR plugin or an upstream PR | **Yes** | **Yes** (the engine knows the scene vs post vs UI passes) | No |

## Difficulty estimate

Estimates assume agent-driven development with you running tests on a Windows PC with a Steam Frame. Calendar time is dominated by hardware test loops, not by writing code.

| Option | Hard parts | Relative effort | Likely quality |
|---|---|---|---|
| A, built from scratch | Hooking three APIs, robust target detection, gaze from two runtimes, D3D11 non-NVIDIA gap | High (many months) | Inconsistent. Works on some titles and does nothing or produces artifacts on others |
| A, contribute to FoveaXR | Adding flatscreen-mod heuristics to an existing GPL codebase | Medium | Same ceiling as A |
| B | A + a profile format + per-title RenderDoc analysis to write profiles | Medium-high, then low per title | Good on profiled titles |
| C (UEVR) | Learning UEVR's renderer hooks; a D3D12 VRS path and a D3D11 NVAPI path | **Medium-low** for one mod that covers hundreds of UE4/UE5 games | Best. It can foveate only the scene passes, per eye |

## Verdict

- **A truly universal hook is viable but has a low ceiling.** FoveaXR shows it can be done, and its own limitations list shows where it breaks. For flatscreen mods in particular, render-target and eye-index ambiguity make heuristics unreliable.
- **Per-title integration where source exists is clearly more straightforward**, and UEVR is the obvious target: open source, C++ plugin API, D3D11 and D3D12, and one integration covers a whole engine family.
- **Closed-source mods (R.E.A.L., VorpX) can only be reached through layer A/B.** Treat them as a later phase, ideally by contributing profiles or heuristics to FoveaXR instead of building a competing hook.
