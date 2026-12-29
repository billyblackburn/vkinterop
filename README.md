# vkinterop

[![CI](https://github.com/billyblackburn/vkinterop/actions/workflows/ci.yml/badge.svg)](https://github.com/billyblackburn/vkinterop/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/billyblackburn/vkinterop)](https://github.com/billyblackburn/vkinterop/releases)
[![C11](https://img.shields.io/badge/C-11-blue.svg)](CMakeLists.txt)
[![Linux](https://img.shields.io/badge/platform-Linux-lightgrey.svg)](#requirements)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**Zero-copy Vulkan buffer, 2D image, and semaphore sharing on Linux — no new protocol, no hidden device.**

> Formerly named `vkshare`; renamed to `vkinterop` to avoid colliding with the unrelated Firefox add-on.

`vkinterop` is a small, zero-dependency C11 library that attaches to your existing `VkInstance` / `VkPhysicalDevice` / `VkDevice` and wraps standard Khronos external-memory and external-semaphore extensions. Your app keeps full ownership of its queues, command buffers, layout transitions, synchronization, and lifetimes — `vkinterop` never creates a `VkDevice` or `VkQueue` and never submits work.

## At a glance

Export a Vulkan buffer as a Linux file descriptor and import it zero-copy on a peer device or process:

```c
#include <vkinterop.h>

vkinterop_device_t *share = NULL;
vkinterop_device_create(instance, physical_device, device, &share);

vkinterop_buffer_info_t info = {
    .size              = 65536,
    .usage             = VK_BUFFER_USAGE_STORAGE_BUFFER_BIT |
                         VK_BUFFER_USAGE_TRANSFER_SRC_BIT   |
                         VK_BUFFER_USAGE_TRANSFER_DST_BIT,
    .handle_type       = VKINTEROP_HANDLE_OPAQUE_FD, /* or VKINTEROP_HANDLE_DMA_BUF */
    .memory_type_index = VKINTEROP_INVALID_MEMORY_TYPE,
};

vkinterop_buffer_t exported;
int fd = -1;
if (vkinterop_export_buffer(share, &info, &exported, &fd) != VK_SUCCESS) {
    fprintf(stderr, "export failed: %s\n", vkinterop_last_error());
}

/* Pass `fd` to another VkDevice, process (SCM_RIGHTS), CUDA, OpenGL/EGL, or HIP. */
vkinterop_buffer_t imported;
vkinterop_import_buffer(peer_share, &info, fd, &imported);
close(fd); /* vkinterop duplicates with FD_CLOEXEC internally */
```

See [API recipes](#api-recipes) below for 2D images (including multi-plane NV12), binary/timeline `OPAQUE_FD` semaphores, and one-shot `SYNC_FD` fences.

## Which Linux handle should I use?

| Handle type | Best for | Notes |
| --- | --- | --- |
| **`OPAQUE_FD`** | **Same-GPU, same-driver** cross-API zero-copy (Vulkan ↔ CUDA, OpenGL/EGL, ROCm/HIP, or another Vulkan device) | Both sides must match the exact 16-byte `deviceUUID`. Supports buffers, images, and permanent binary/timeline semaphores. |
| **`DMA_BUF`** | **Cross-driver / kernel subsystem** sharing (Wayland, GBM, PipeWire, Intel Level Zero, PRIME) | Works with DRM format modifiers (`VK_IMAGE_TILING_DRM_FORMAT_MODIFIER_EXT`), including single-plane and multi-plane NV12/DCC images. |
| **`SYNC_FD`** | **Explicit one-shot Linux `sync_file` fences** (compositors, PipeWire, Level Zero) | Binary semaphores only; export after `vkQueueSubmit`, `poll()`-compatible, `fd == -1` = already signaled, temporary import (`VK_SEMAPHORE_IMPORT_TEMPORARY_BIT`). |

## What `vkinterop` provides

Built directly on four standard Khronos extensions (`VK_KHR_external_memory_fd`, `VK_EXT_external_memory_dma_buf`, `VK_EXT_image_drm_format_modifier`, `VK_KHR_external_semaphore_fd`):

- **Device attachment & capability probing:** `vkinterop_device_create`, `vkinterop_device_caps`, `vkinterop_query_image_support`, `vkinterop_query_buffer_support`, `vkinterop_find_drm_modifier`, `vkinterop_query_drm_modifier_planes`.
- **Shareable buffers:** `vkinterop_export_buffer` / `vkinterop_import_buffer` (`OPAQUE_FD` and `DMA_BUF`), duplicating imported FDs with `FD_CLOEXEC`, validating positive `fstat` sizes, and using `vkGetMemoryFdPropertiesKHR` for `DMA_BUF` only.
- **Shareable 2D images (including multi-plane NV12):** `vkinterop_export_image` / `vkinterop_import_image` across `LINEAR`, `OPTIMAL`, and `DRM_FORMAT_MODIFIER_EXT` (with automatic modifier selection). Supports multi-plane modifiers (NV12 `VK_FORMAT_G8_B8R8_2PLANE_420_UNORM`, AMD DCC, up to `VKINTEROP_MAX_IMAGE_PLANES = 4`) backed by one `VkDeviceMemory` / one DMA-BUF FD with per-plane `offset`, `size`, and `row_pitch`; disjoint multi-plane flags (`VK_IMAGE_CREATE_DISJOINT_BIT`) fail loudly. Optional `view_formats[]` / `view_format_count` populate `VkImageFormatListCreateInfo` on query/export/import, enabling `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT` + DRM modifier images (e.g. R8/R8G8 NV12 plane views).
- **External semaphores:** Permanent `OPAQUE_FD` (binary & timeline via `vkinterop_export_semaphore` / `vkinterop_import_semaphore`) and one-shot `SYNC_FD` (`vkinterop_create_semaphore`, `vkinterop_export_sync_fd`, `vkinterop_import_sync_fd`).
- **Loud, actionable errors:** Every function returns `VkResult` and records a thread-local diagnostic in `vkinterop_last_error()`.

## Cross-API demos & verified hardware

`libvkinterop` stays pure C11 Vulkan with zero vendor SDK dependencies. Optional, CMake-gated adapters live in [`examples/`](examples/); see [`docs/vendors.md`](docs/vendors.md) for the FD-ownership, UUID-matching, and synchronization guide.

| Target runtime | Example | Handle & sync | Status |
| --- | --- | --- | --- |
| **Vulkan ↔ Vulkan** | [`tests/test_vkinterop.c`](tests/test_vkinterop.c) | `OPAQUE_FD` + `DMA_BUF`, binary/timeline `OPAQUE_FD`, binary `SYNC_FD` | Verified (RADV, NVIDIA, Lavapipe) |
| **NVIDIA CUDA** *(+ PyTorch)* | [`examples/vkinterop_cuda_demo.c`](examples/vkinterop_cuda_demo.c) | `OPAQUE_FD` buffer + timeline `OPAQUE_FD` | Verified (RTX 4060 / 5090 + VVL) |
| **OpenGL / EGL** | [`examples/vkinterop_gl_demo.c`](examples/vkinterop_gl_demo.c) | `OPAQUE_FD` buffer + 2 binary `OPAQUE_FD` sems | Verified (RADV + RTX 3070/4060 + VVL) |
| **GBM / Wayland** | [`examples/vkinterop_gbm_demo.c`](examples/vkinterop_gbm_demo.c), [`examples/vkinterop_wayland_demo.c`](examples/vkinterop_wayland_demo.c) | `DMA_BUF` + DRM format modifier | Verified (RADV GBM+Wayland; NVIDIA GBM) |
| **AMD ROCm / HIP** *(+ PyTorch)* | [`examples/vkinterop_hip_demo.c`](examples/vkinterop_hip_demo.c) | `OPAQUE_FD` buffer + PCI BDF fallback (host-fence sync on ROCm 7.2.4 Linux) | Verified (Radeon AI PRO R9700 / `gfx1201`, RADV Mesa 25.2.8 + ROCm 7.2.4, VVL `1.4.363`) |
| **Intel Level Zero / SYCL** | [`examples/vkinterop_l0_demo.c`](examples/vkinterop_l0_demo.c) | `DMA_BUF` buffer (host fence today; `SYNC_FD` ready in `libvkinterop`) | Compile-verified (Level Zero 1.37.0, `-Wall -Wextra`); runtime pending Intel GPU |

> **Python zero-copy pipelines:** See [`pahoehoe/examples/integrations/`](https://github.com/billyblackburn/pahoehoe/tree/main/examples/integrations) for end-to-end Python workflows built on vendored `vkinterop` (Vulkan compute → CUDA/PyTorch/CuPy `__cuda_array_interface__` → EGL/OpenGL textures).

### Verified driver matrix

| Stack | Image + Buffer + IPC + Timeline + `SYNC_FD` | GBM | Wayland | CUDA | OpenGL / EGL | OBS (`obs-vkinterop`) | VVL + SyncVal |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **AMD RADV** (Steam Deck, Mesa 26.2) | Pass (`DMA_BUF` + `OPAQUE_FD`, tiled `0x200000008401b03`, NV12 tiled/linear, `SYNC_FD`) | Pass | Pass | N/A | **Pass** (2 binary sems) | Pass (OBS 33.0.3 explicit DRM syncobj) | Pass + ASan/UBSan/LSan |
| **AMD RADV (RDNA 4)** (Radeon AI PRO R9700 / `gfx1201`, Mesa 25.2.8, ROCm 7.2.4) | Pass (`DMA_BUF` + `OPAQUE_FD`, NV12 tiled `0x200000000000305` + linear `0x0`, `SYNC_FD`)\* | Pass (`renderD129`) | — | **ROCm/HIP: Pass** (`OPAQUE_FD` zero-copy buffer, host-fence sync)\*\* | **Pass** (`radeonsi`, 2 binary sems) | — | Pass (VVL `1.4.363` + SyncVal) |
| **NVIDIA** (RTX 3070 `595.99`/`615.71`, 4060 `580.178`, 5090 `620.73`) | Pass (`DMA_BUF` + `OPAQUE_FD`, tiled `0x300000000606015`, `SYNC_FD` on `615.71.09`) | Pass | Headless | **Pass** (`CUdeviceptr` + timeline=1/2) | **Pass** (3070/4060, 2 binary sems) | — | Pass |
| **Mesa Lavapipe** (Ubuntu 24.04 CI) | Pass (`SYNC_FD`) | Skip (no DRM node) | Headless | N/A | Skip (UUID mismatch) | — | Pass + ASan/UBSan/LSan |

<sub>\*On Mesa 25.2.8 RADV GFX1201, importing a dedicated `OPAQUE_FD` image with `VK_IMAGE_TILING_LINEAR` hits a driver surface-metadata bug; use `DMA_BUF` + `DRM_FORMAT_MOD_LINEAR` (`0`) for linear external images. \*\*ROCm 7.2.4 on Linux returns `hipErrorInvalidValue`/`hipErrorNotSupported` from `hipImportExternalSemaphore` across binary/timeline FD modes; `vkinterop_hip_demo` falls back to host-fence sync while keeping the `OPAQUE_FD` buffer zero-copy.</sub>

## Requirements

- **OS:** Linux (POSIX file descriptors).
- **Build:** C11 compiler, CMake 3.20+, Vulkan 1.2+ loader and headers.
- **Caller device setup:** Enable the extensions you use on your `VkDevice` (`VK_KHR_external_memory_fd`, `VK_KHR_external_semaphore_fd`, `VK_EXT_external_memory_dma_buf`, `VK_EXT_image_drm_format_modifier`), plus the Vulkan 1.2 `timelineSemaphore` feature if using timeline semaphores.

## Build & test

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

If only `libvulkan.so.1` is installed (no `libvulkan.so` dev symlink), add `-DVulkan_LIBRARY=/usr/lib/x86_64-linux-gnu/libvulkan.so.1`.

```bash
# Native GPU + Khronos Validation Layers + Synchronization Validation
VKINTEROP_VALIDATION=1 \
VK_ADD_LAYER_PATH=/usr/share/vulkan/explicit_layer.d \
ctest --test-dir build --output-on-failure

# Direct multi-plane NV12 roundtrip (tiled + linear DRM modifiers)
VKINTEROP_VALIDATION=1 VKINTEROP_REQUIRE_MULTIPLANE=1 \
VK_ADD_LAYER_PATH=/usr/share/vulkan/explicit_layer.d \
./build/vkinterop_test --multi-plane

# Force Mesa Lavapipe and fail if no shareable image path works
LVP=$(ls /usr/share/vulkan/icd.d/lvp_icd*.json | head -n 1)
VK_DRIVER_FILES="$LVP" VK_ICD_FILENAMES="$LVP" \
VKINTEROP_REQUIRE_INTEROP=1 \
ctest --test-dir build --output-on-failure
```

<details>
<summary>Full 8-step test ladder, ASan/UBSan/LSan, GBM/Wayland demos &amp; NVIDIA checks</summary>

### Test ladder

`ctest` runs the full ladder (each test skips cleanly when a driver or host lacks a capability; set `VKINTEROP_REQUIRE_INTEROP=1` to fail instead):

1. **Single-process roundtrip (`vkinterop_test`, `--multi-plane`):** Two logical `VkDevice`s on one physical device; exports/imports single-plane and multi-plane NV12 DRM-modifier images (tiled & linear), verifies both NV12 planes bit-for-bit, checks `plane_count`/`plane_layouts` and `FD_CLOEXEC`, and rejects missing/mismatched layouts and disjoint flags (`VKINTEROP_REQUIRE_MULTIPLANE=1` turns skips into failures).
2. **Real cross-process IPC (`--ipc`, `--ipc-buffer`):** Forks and `exec`s a separate consumer process; passes image/buffer and semaphore FDs over a `SOCK_SEQPACKET` Unix socket with `SCM_RIGHTS` (`MSG_CMSG_CLOEXEC`); both processes close FDs immediately after send/import.
3. **Semaphore ping-pong + SyncVal (`vkinterop_test`, `--timeline`, `--sync-fd`):** Four GPU passes alternating producer/consumer without `vkDeviceWaitIdle` for images and buffers. Timeline tests run in a dedicated process to avoid older VVL fd-reuse false positives. `SYNC_FD` tests cover `FD_CLOEXEC`, `poll()`, `fd == -1` already-signaled import, semaphore reuse, 4-pass ping-pong, and a 100-cycle FD leak check.
4. **FD leak & error stress (`vkinterop_test`):** 1,000 export/import/destroy cycles each for images and buffers with open-FD count assertions, plus closed-FD, mismatched size/format, oversized buffer, and invalid-argument rejection (each must set `vkinterop_last_error()`).
5. **Real GBM consumer (`vkinterop_gbm_demo`):** Built automatically when `libgbm.so.1` is present; allocates a headless GBM BO on `/dev/dri/renderD128` (or `$VKINTEROP_DRM_RENDER_NODE`), imports its DMA-BUF FD via `vkinterop`, writes/reads a pattern, and verifies stride metadata (`VKINTEROP_REQUIRE_GBM=1` fails on skip).
6. **Real Wayland/GBM presentation (`vkinterop_wayland_demo`):** Built when `libgbm` and `wayland-client` are present (protocol bindings live in [`examples/wayland_protocols/`](examples/wayland_protocols/)). Negotiates a modifier via `zwp_linux_dmabuf_v1` v3, imports a GBM BO into Vulkan, renders a pattern, and presents it on an xdg-shell window (`VKINTEROP_WAYLAND_MS=1500 ./build/vkinterop_wayland_demo`; `VKINTEROP_REQUIRE_WAYLAND=1` fails on skip).
7. **Vulkan ↔ CUDA (`vkinterop_cuda_demo`):** Built when `cuda.h` and `libcuda` are present; matches GPU UUID, imports a 64 KiB `OPAQUE_FD` buffer + timeline semaphore via `cuImportExternalMemory` / `cuImportExternalSemaphore`, and verifies a bidirectional roundtrip (`timeline=1` / `timeline=2`) bit-for-bit.
8. **Vulkan ↔ OpenGL/EGL (`vkinterop_gl_demo`):** Built when `libEGL.so.1` and `libGL.so.1` are present (uses [`examples/egl_gl_abi.h`](examples/egl_gl_abi.h), no GL/EGL dev headers needed). Creates a headless `EGL_PLATFORM_SURFACELESS_MESA` GL 4.5 context, matches `GL_DEVICE_UUID_EXT`, imports an `OPAQUE_FD` buffer + two binary semaphores, and verifies bidirectional transfers (`VKINTEROP_REQUIRE_GL=1` fails on skip).

Optional SDK-gated scaffolds (`vkinterop_hip_demo` for ROCm/HIP and `vkinterop_l0_demo` for Level Zero) build automatically when their headers and loaders are installed.

### AddressSanitizer / LeakSanitizer

```bash
cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DVKINTEROP_SANITIZE=ON
cmake --build build-asan
ASAN_OPTIONS=detect_leaks=1:halt_on_error=1 \
UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 \
LSAN_OPTIONS=suppressions=tests/lsan.supp \
./build-asan/vkinterop_test
```

`tests/lsan.supp` suppresses only one-time third-party runtime/driver init allocations; `vkinterop` allocations are never suppressed.

### NVIDIA / second-vendor check

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
VKINTEROP_VALIDATION=1 VKINTEROP_REQUIRE_INTEROP=1 \
LSAN_OPTIONS=suppressions=tests/lsan.supp \
ctest --test-dir build --output-on-failure
```

</details>

## API recipes

### Shareable 2D image (single-plane or multi-plane NV12)

```c
vkinterop_image_info_t info = {
    .width             = 64,
    .height            = 64,
    .format            = VK_FORMAT_R8G8B8A8_UNORM,
    .usage             = VK_IMAGE_USAGE_TRANSFER_SRC_BIT |
                         VK_IMAGE_USAGE_TRANSFER_DST_BIT |
                         VK_IMAGE_USAGE_SAMPLED_BIT,
    /* RADV requires DRM format modifier tiling for DMA-BUF images. */
    .tiling            = VK_IMAGE_TILING_DRM_FORMAT_MODIFIER_EXT,
    .drm_modifier      = VKINTEROP_DRM_MODIFIER_AUTO,
    .handle_type       = VKINTEROP_HANDLE_DMA_BUF,
    .memory_type_index = VKINTEROP_INVALID_MEMORY_TYPE,
};

vkinterop_image_t exported;
int fd = -1;
if (vkinterop_export_image(share, &info, &exported, &fd) != VK_SUCCESS) {
    fprintf(stderr, "export failed: %s\n", vkinterop_last_error());
    return 1;
}

vkinterop_image_info_t peer_info = info;
peer_info.drm_modifier = exported.drm_modifier;
if (exported.plane_count > 1) {
    /* Multi-plane DRM modifier (e.g. NV12 or AMD DCC): forward producer plane layouts. */
    peer_info.plane_count = exported.plane_count;
    memcpy(peer_info.plane_layouts, exported.plane_layouts, sizeof(peer_info.plane_layouts));
}

vkinterop_image_t imported;
vkinterop_import_image(peer_share, &peer_info, fd, &imported);
close(fd); /* vkinterop keeps its own FD_CLOEXEC duplicate */

vkinterop_image_destroy(peer_share, &imported);
vkinterop_image_destroy(share, &exported);
```

### Permanent `OPAQUE_FD` semaphore (binary or timeline)

```c
vkinterop_semaphore_info_t sem_info = {
    .handle_type = VKINTEROP_HANDLE_OPAQUE_FD,
    .timeline    = VK_FALSE, /* set VK_TRUE + .initial_value = 0 for timeline */
};

vkinterop_semaphore_t producer_sem, consumer_sem;
int sem_fd = -1;
vkinterop_export_semaphore(producer_share, &sem_info, &producer_sem, &sem_fd);
vkinterop_import_semaphore(consumer_share, &sem_info, sem_fd, &consumer_sem);
close(sem_fd);
```

### One-shot `SYNC_FD` fence handoff

```c
vkinterop_semaphore_info_t sync_info = {
    .handle_type = VKINTEROP_HANDLE_SYNC_FD,
    .timeline    = VK_FALSE,
};

vkinterop_semaphore_t producer_sync, consumer_sync;
vkinterop_create_semaphore(producer_share, &sync_info, &producer_sync);

/* Submit work signaling producer_sync.semaphore, then export its sync_file fd. */
int sync_fd = -1;
vkinterop_export_sync_fd(producer_share, &producer_sync, &sync_fd);
/* sync_fd == -1 is valid per Vulkan spec (already signaled); otherwise FD_CLOEXEC is set. */

vkinterop_import_semaphore(consumer_share, &sync_info, sync_fd, &consumer_sync);
if (sync_fd >= 0) close(sync_fd); /* or poll() it first; vkinterop kept a duplicate */

/* Reuse consumer_sync on later passes after its prior wait completes: */
/* vkinterop_import_sync_fd(consumer_share, &consumer_sync, next_sync_fd); */
```

<details>
<summary>Driver notes &amp; layout contract (RADV, NVIDIA, Lavapipe, multi-plane NV12)</summary>

- **AMD RADV:** Plain `LINEAR`/`OPTIMAL` DMA-BUF images report unsupported; use `VK_IMAGE_TILING_DRM_FORMAT_MODIFIER_EXT` with `drm_modifier = VKINTEROP_DRM_MODIFIER_AUTO` on export and pass `exported.drm_modifier` to the importer.
- **Multi-plane DRM modifiers (v0.2+):** Supports 2D images (`mipLevels=1`, `arrayLayers=1`, `samples=1`, exclusive sharing, `initialLayout=VK_IMAGE_LAYOUT_UNDEFINED`). Multi-plane modifiers (NV12 `VK_FORMAT_G8_B8R8_2PLANE_420_UNORM`, AMD DCC) share one `VkDeviceMemory` and one DMA-BUF FD with per-plane `plane_layouts[]` (up to `VKINTEROP_MAX_IMAGE_PLANES = 4`). Imports must pass the producer's `plane_count` and `plane_layouts`, or fail loudly with `VK_ERROR_INVALID_DRM_FORMAT_MODIFIER_PLANE_LAYOUT_EXT`. Disjoint multi-plane images (`VK_IMAGE_CREATE_DISJOINT_BIT`) are rejected loudly. `vkinterop_find_drm_modifier` prefers single-plane modifiers and falls back to multi-plane modifiers. Verified on Steam Deck RADV `VANGOGH` for NV12 tiled (`0x200000008401b03`) and linear (`0x0`); Lavapipe reports overlapping non-disjoint NV12 plane layouts so the layout test skips there. When `view_format_count > 0` (e.g. NV12 plane views with `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT`), query/export/import attach `VkImageFormatListCreateInfo`; mutable DRM images require non-empty `view_formats`, and `view_formats` require `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT`.
- **NVIDIA:** Drivers may return exported FDs without `FD_CLOEXEC` (`vkinterop` sets it explicitly) and may pad small DMA-BUF allocations (e.g. a 64×64 RGBA8 BO backed by a 64 KiB FD), so mismatch checks compare against the actual FD size. `SYNC_FD` export/import, `poll()`, `fd == -1`, reuse, and 4-pass ping-pong are verified clean under VVL + SyncVal on RTX 3070 (`615.71.09`).
- **Lavapipe:** May expose DMA-BUF linear or `OPAQUE_FD`-only depending on Mesa version; tests probe dynamically.
- **Layout, visibility, and DRM fourcc mapping are app-owned:** `vkinterop` never transitions layouts or submits work. Remember that transitioning from `VK_IMAGE_LAYOUT_UNDEFINED` is allowed to discard contents under Vulkan rules; match producer/consumer layouts and sync accordingly.

</details>

## How `vkinterop` compares

`vkinterop` is a small, auditable C11 interop building block rather than an allocator or media framework:

| Project | Focus | Difference from `vkinterop` |
| --- | --- | --- |
| **VulkanMemoryAllocator (VMA)** | C++ Vulkan memory allocator | Allocator-first; `vkinterop` wraps OS FDs, semaphores, capability probing, and cross-API handoffs in pure C11. |
| **`libplacebo` / FFmpeg `hwcontext_vulkan`** | Full rendering / video frameworks | Large GPU/media pipelines with their own abstractions; `vkinterop` attaches directly to your existing `VkDevice` with zero extra deps. |
| **NVIDIA / Khronos SDK samples** | One-off API-pair snippets | Copy-paste samples per vendor; `vkinterop` is a reusable, VVL+SyncVal+ASan-tested library with `FD_CLOEXEC`, size checks, and capability queries. |
| **SDL3 GPU / `wgpu` / Dawn** | Cross-API GPU abstractions | Hide raw OS handles behind a new API; `vkinterop` exposes standard Linux FDs and semaphores directly. |

## Scope & non-goals

`vkinterop` deliberately does **not**:

- invent a new interop protocol — it only wraps standard Khronos Vulkan extensions;
- target Windows `HANDLE` / Win32 interop (Linux POSIX FD-only so every path stays VVL + SyncVal + ASan verified on real hardware);
- create or own a `VkDevice`, `VkQueue`, surface, swapchain, or compositor protocol;
- make a non-Vulkan app Vulkan-capable — it is for apps that already have (or add) a Vulkan device;
- provide DRM syncobj timeline wrappers yet.

## License

MIT — see [LICENSE](LICENSE).
