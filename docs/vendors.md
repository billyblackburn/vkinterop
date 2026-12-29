# Cross-vendor bridge guide

`libvkinterop` stays pure C11 Vulkan with zero vendor SDK dependencies. Each vendor or
subsystem adapter sits on top as an optional, CMake-gated example under [`examples/`](../examples/).

## Handle types: `OPAQUE_FD` vs. `DMA_BUF` (and `SYNC_FD`)

| Handle type | What it crosses | Requirements & quirks |
| --- | --- | --- |
| **`OPAQUE_FD`** | Same-GPU, same-driver cross-API zero-copy (CUDA, ROCm/HIP, `GL_EXT_memory_object_fd`, binary & timeline semaphores) | Both sides **must** match the exact 16-byte `deviceUUID` (`VkPhysicalDeviceIDProperties.deviceUUID`). Never call `vkGetMemoryFdPropertiesKHR` on `OPAQUE_FD` (forbidden by Vulkan spec). |
| **`DMA_BUF`** | Different drivers and Linux kernel subsystems (Wayland, GBM, PipeWire, Intel Level Zero, cross-GPU PRIME where supported) | Uses `VK_EXT_external_memory_dma_buf`; images on RADV also need `VK_EXT_image_drm_format_modifier`. Always validate plane count (`1..4` in v0.2; NV12 = 2; query with `vkinterop_query_drm_modifier_planes`) and DRM fourcc/modifier compatibility. |
| **`SYNC_FD`** | Explicit one-shot binary `sync_file` fences across Linux compositors, PipeWire, and Intel Level Zero | Uses `VK_EXTERNAL_SEMAPHORE_HANDLE_TYPE_SYNC_FD_BIT` via `vkinterop_create_semaphore` + `vkinterop_export_sync_fd` (after `vkQueueSubmit`) and temporary import (`VK_SEMAPHORE_IMPORT_TEMPORARY_BIT`). Accepts `fd == -1` (already signaled) and supports `poll()`. Binary only; rejected for memory handles. Verified on AMD RADV, NVIDIA (RTX 3070, `615.71.09`), and Mesa Lavapipe. |

## Adapter contract matrix

| Runtime | Example file | Handle type | UUID match | Sync primitive | Import fd ownership |
| --- | --- | --- | --- | --- | --- |
| **Vulkan ↔ Vulkan** | [`tests/test_vkinterop.c`](../tests/test_vkinterop.c) *(verified RADV, NVIDIA RTX 3070 `615.71.09`, Lavapipe)* | `OPAQUE_FD` + `DMA_BUF` | Same physical device | Binary + timeline `OPAQUE_FD`, binary `SYNC_FD` | `vkinterop_import_*` duplicates fd (`FD_CLOEXEC`); caller closes original |
| **NVIDIA CUDA** *(+ PyTorch CUDA)* | [`examples/vkinterop_cuda_demo.c`](../examples/vkinterop_cuda_demo.c) *(verified RTX 4060/5090)* | `OPAQUE_FD` (`allocation_size`, `dedicated_allocation`) | `CUuuid` == `deviceUUID` | Timeline `OPAQUE_FD` (`cuImportExternalSemaphore`) | CUDA takes ownership of fd on success |
| **AMD ROCm / HIP** *(+ PyTorch ROCm)* | [`examples/vkinterop_hip_demo.c`](../examples/vkinterop_hip_demo.c) *(verified Radeon AI PRO R9700 / `gfx1201`, RADV Mesa 25.2.8 + ROCm 7.2.4)* | `OPAQUE_FD` (`allocation_size`, `dedicated_allocation`) | `hipUUID` == `deviceUUID` (with `VK_EXT_pci_bus_info` ↔ `hipDeviceGetPCIBusId` fallback for RADV) | Timeline `OPAQUE_FD` (`hipImportExternalSemaphore`), host-fence fallback on Linux ROCm 7.2.4 | HIP takes ownership of fd on success |
| **OpenGL / EGL** | [`examples/vkinterop_gl_demo.c`](../examples/vkinterop_gl_demo.c) *(verified RADV + RTX 4060)* | `OPAQUE_FD` (`allocation_size`, `dedicated_allocation`) | `GL_DEVICE_UUID_EXT` == `deviceUUID` | Two binary `OPAQUE_FD` semaphores (`GL_EXT_semaphore_fd`) | OpenGL takes ownership of fd on success |
| **Intel Level Zero / SYCL** | [`examples/vkinterop_l0_demo.c`](../examples/vkinterop_l0_demo.c) *(compile-verified L0 1.37.0; runtime pending Intel GPU)* | `DMA_BUF` (`ze_external_memory_import_fd_t`) | `ze_device_uuid_t` == `deviceUUID` | Host fence in demo (`SYNC_FD` available in `libvkinterop`) | Caller closes fd after `zeMemAllocDevice` returns |
| **GBM / Wayland** | [`examples/vkinterop_gbm_demo.c`](../examples/vkinterop_gbm_demo.c), [`examples/vkinterop_wayland_demo.c`](../examples/vkinterop_wayland_demo.c) | `DMA_BUF` + DRM modifier | DRM render node | Implicit sync (`SYNC_FD` / DRM syncobj roadmap) | `vkinterop_import_image` duplicates fd; caller closes original |

## Key driver pitfalls handled for you

- **`FD_CLOEXEC` enforcement:** NVIDIA drivers may return exported fds without `FD_CLOEXEC`; `vkinterop` sets it before returning.
- **Allocation size vs. logical size:** CUDA/HIP/OpenGL import calls expect `shared_buf.allocation_size` (which may be padded, e.g., 64 KiB on NVIDIA), while mapping/buffer storage uses `shared_buf.size`.
- **Dedicated allocations:** Pass `shared_buf.dedicated_allocation` through to `CUDA_EXTERNAL_MEMORY_DEDICATED`, `hipExternalMemoryDedicated`, or `GL_DEDICATED_MEMORY_OBJECT_EXT`.
- **Exact fd ownership:** Keep track of whether the consumer duplicates (`vkinterop_import_*`, Level Zero) or consumes (`cuImportExternal*`, `hipImportExternal*`, `glImport*FdEXT`) the fd — never double-close.
- **RADV vs. ROCm `deviceUUID` mismatch:** Mesa RADV derives `deviceUUID` from PCI BDF while ROCm `hipDeviceGetUuid` returns KFD `unique_id` (or `"XX..."` on APUs), so [`examples/vkinterop_hip_demo.c`](../examples/vkinterop_hip_demo.c) falls back to matching `VK_EXT_pci_bus_info` against `hipDeviceGetPCIBusId` (verified on R9700 `0000:07:00.0`).
- **Linux ROCm 7.2.4 `hipImportExternalSemaphore` unimplemented:** On Radeon AI PRO R9700 (`gfx1201`, ROCm 7.2.4 Linux), `hipImportExternalMemory(hipExternalMemoryHandleTypeOpaqueFd)` works zero-copy bit-for-bit in both directions, whereas `hipImportExternalSemaphore` returns `hipErrorNotSupported (801)` for binary `OpaqueFd` / timeline `OpaqueFd` and `hipErrorInvalidValue (1)` for timeline `TimelineSemaphoreFd`. [`examples/vkinterop_hip_demo.c`](../examples/vkinterop_hip_demo.c) falls back gracefully to host-fence synchronization when those error codes are returned while keeping the buffer zero-copy.
- **Mesa 25.2.8 RADV GFX1201 `VK_IMAGE_TILING_LINEAR` + `OPAQUE_FD` quirk:** On RDNA 4 (`gfx1201`) with Mesa 25.2.8, importing a dedicated `OPAQUE_FD` image with `VK_IMAGE_TILING_LINEAR` miscomputes surface tiling/pitch metadata in `radv_BindImageMemory` (reinterpreting it as GFX12 micro-tiled). Use `DMA_BUF` + `DRM_FORMAT_MOD_LINEAR` (`0`) for linear external images (verified bit-for-bit on R9700).

## Downstream consumers

- **[`pahoehoe`](https://github.com/billyblackburn/pahoehoe):** Vendors `vkinterop` statically into `libpahoe.so` to power `kDLVulkan = 7` DLPack capsules and `export_external_buffer` / `export_semaphore` primitives while keeping `numpy` as the only required Python dependency.
- **`obs-vkinterop`:** Zero-copy Vulkan → OBS Studio source plugin using `DMA_BUF` images and explicit sync.
