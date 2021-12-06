As of GRVK 0.5, the following Vulkan extensions are required on top of Vulkan 1.2:
- `VK_EXT_custom_border_color`
- `VK_EXT_extended_dynamic_state`
- `VK_EXT_shader_demote_to_helper_invocation`
- `VK_KHR_dynamic_rendering`
- `VK_KHR_swapchain`

On Linux, `wine 6.21` or `Proton 6.21-GE` or newer are required. Mainline Proton doesn't currently support `VK_KHR_dynamic_rendering`.

### AMD Linux

RADV is the main supported driver. Use `mesa 22.0` or newer, or `mesa-git e914a67` (12/05/2021) or newer.

AMDVLK might work but is untested, as my GPU is not supported anymore.

### AMD Windows

`Adrenalin 21.11.3` or newer is required. [BF4 works with minor glitches](https://github.com/libcg/grvk/issues/10#issuecomment-986449884).

### Intel

Mostly untested.

### Nvidia

Nvidia GPUs are not currently supported (see [#28](https://github.com/libcg/grvk/pull/28#issuecomment-954981426)). The lack of uniform buffers in Mantle would make it very slow on Nvidia GPUs, until Nvidia fixes their hardware.