- Setting smoothing to a very low value (<0.10) can result in stuttery camera movement. **Fixed**.

- Rare issue with re-use of render textures (screen buffers) when using TUFX and an HDR monitor, sometimes resulting in the screen output appearing in the background of the main camera output. **Currently investigating**.

- IVA views and aero effects aren't visible through the main camera. **Planning to fix**.

- When importing a trace in Blender, any parts not using the standard scaling, notably small SAS modules, will be at the wrong scale and need to be fixed in Edit mode. **Planning to fix**.

- There is an incompatibility with Scatterer and HDRI capture that causes the edges of clouds to look black, and not always map to the planet properly. **Planning to fix**.

- With Draw UI enabled on the main camera output, moving UI elements like vessel labels appear in the wrong place when using any smoothing. This is due to the UI being copied from the screen instead of rebuilt from scratch. **Won't fix**.

- Mod windows rendered with IMGUI (any windows like Mechjeb) don't appear in the main camera output with Draw UI enabled, this is because they're added to the screen after all normal rendering is complete. **Won't fix**.