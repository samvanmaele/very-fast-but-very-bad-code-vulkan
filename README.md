# Triangle v1 (Archived)

> **Note:** Triangle v1 is deprecated and fundamentally broken as a benchmark. The code and leaderboards are kept as an archive.


## What Triangle v1 Actually Did

Triangle v1 is a minimal Vulkan graphics engine designed to push rendering a single triangle to as much FPS as possible:

- **Small window:** It opens a `7x6` window and renders a single red triangle.
- **Static command buffer:** A single primary command buffer is recorded once at startup and re-submitted repeatedly on a dedicated high-priority render thread pinned to a core.
- **No sync:** The render loop doesn't use fences and semaphores. This was done due to the waiting on the GPU taking a lot of the render time and the GPU being idle a lot due to it.
- **Counter on different thread:** After each render call, the render thread increments the frame counter. The main thread uses this to calculate the fps value once per second.
- **Flags:** Supports `--use-igpu` and `--use-llvmpipe` to target integrated GPUs or software rendering.

---

## Why Triangle v1 Is Broken

If you look at the leaderboard, it's obvious that v1 didn't really measure GPU rendering performance.
Here is why:

### 1. Dropped GPU sync (missing semaphores, fences, and image acquisition)
Profiling showed that an estimated half the frame time was spent waiting on GPU sync (semaphores/fences). To get more actually rendered frames we had to remove it, at the cost of the counter not being verified rendered frames.
Because the CPU never waits for the GPU or swapchain, there is no guarantee the GPU actually rendered all frames. The loop just makes draw-calls as fast as it can, meaning frames are most likely being dropped, overwritten in-flight, or never fully rasterized.

### 2. Res is too small (`7x6` 2D)
A `7x6` framebuffer is 42 pixels total, with shading, raster, and memory bandwidth costing basically nothing. Because GPU work per frame is nothing, v1 mostly benchmarks how fast the CPU can submit draw calls.

### 3. CPU to GPU latency favoring iGPUs
Since draw-calls and CPU to GPU speed overhead matters a lot at these high numbers, integrated GPUs and fast single-core devices can easily beat much stronger devices.

### 4. Compositor bottleneck
v1 renders through a normal window surface through the compositor rather than drawing directly to the display. due to this the compositor and OS became one of the biggest bottlenecks. Swapping to `labwc` produced huge jumps that were unrelated to performance.

### 5. Loose measurement spec & decoupled FPS counter
v1 had no spec defining what counted as a rendered frame (driver submission / presentation / completed GPU raster). The FPS printout simply used incremented counter on a loop on another thread, without GPU timestamps, completion barriers, or hardware performance counters verifying that frames were actually rendered.

### 6. No anti-cheat or frame verification
Verification of results were based on trust that scores were legitimately rendered. Anyone could modify the code to inflate the counter. Submissions were judged mostly by vibes and only actually checked on the higher scores.

### 7. No formal categories
The leaderboards mixed standard Vulkan desktop runs with meme devices, like an HP Prime G2 graphing calculator that didn't support the actual code.

---

# INSTRUCTIONS

You'll need: clang, gcc, vulkan-loader, vulkan-headers, glfw, sdl3, pkg-config, glm, lld. 
modify makefile to point at your vulkan lib and sdl3 lib, you can choose either clang or gcc. then 'make run'

# Leaderboard (Linux)

| # | Name | FPS | OS | CPU | GPU | RAM |
|---|------|-----|----|-----|-----|-----|
| 1. | Quack | 102748 | NixOS | i9-13900 (ES Q0L4) 7.6GHz OC unlocked | RTX 4070 Super | 2x8GB DDR4-4000C16 @ 5366MT/s C11 |
| 2. | owobred | 70854 | NixOS | Ryzen 9 9950X | RX 9070 XT | 64GB DDR5 |
| 3. | afunyun | 64150 | nobara.fc42 (6.16 kernel) |  AMD Ryzen 9 5900X 4.3ghz(locked) |  RTX 3080 10gb | 4x 16GB DDR4-3200 @ 3200 MT/s C16 |
| 4. | Iggly | 47059 | NixOS | i7-1260P | Xe Graphics (integrated) |  |
| 5. | superbox | 46494 | Mint | i7-12700K 5.1GHz overclock | RTX 4070 Ti | 2x32GB DDR4-3200C16 @ 3800MT/s C18 |
| 6. | Sam | 41784 | CachyOS | Ryzen 9 5950x | RTX 3090 |  |
| 7. | Semicolon | 32100 | Arch | Ryzen 9 5950x | RX 6800 XT | 4x16GB DDR4-3600C16 @ 3600MT/s C16 |
| 8. | Iggly | 30573 | CachyOS | Z1 Extreme | AMD Phoenix |  |
| 9. | Shuni | 27158 | NixOS | Ryzen 9 7950X | AMD Raphael (integrated) |  |
| 10. | konii | 26364 | NixOS | Ryzen 5 7600 | AMD Raphael (integrated) | 2x16GB DDR5-5200C30 @ 6000MT/s C30 |
| 11. | Prism | 22809 | Custom | HP Prime G2 RevD | (Graphing Calculator) |  |
| 12. | toast | 17000 | NixOS | Ryzen 9 5900x | RTX 5070 Ti |  |
| 13. | Sqbika | 13768 | NixOS | Ryzen 5 3600 | RX 9060 XT |  |
| 14. | Sqbika | 13337 | NixOS | i7-9750H | GTX 1650M |  |
| 15. | Assist | 13037 | CachyOS | i3-8100U | UHD 620 |  |
| 16. | unkomp | 9458 | Arch |  |  |  |
| 17. | Quack | 672 | TizenOS | Quad core ARM cortex? (Samsung Smart Fridge) | Mali GPU | 2GB |
| 18. | Elvyn | 0 | NixOS | Ryzen 9 7950X ES |  RTX 3080 |  2x32GB DDR5-6000 |

# Leaderboard (Windows)

| # | Name | FPS | OS | CPU | GPU | RAM |
|---|------|-----|----|-----|-----|-----|
| 1. | Quack | 51304 | Tiny 10 | i9-13900 (ES Q0L4) 7.6GHz OC unlocked | RTX 4070 Super | 2x8GB DDR4-4000C16 @ 4933MT/s C11 |
| 2. | Redston | 36819 | Windows 11 | Ryzen 7 7800X3D | RX 7900 XTX |  2x16GB DDR5-6400 6400MT/s |
| 3. | caibi | 34447 | Windows 10(19044.3324; Tiny10-Modified) | i7-14700F | RTX 4060 | 2x16GB DDR5-6600 @ 6600MT/s C32 |
| 4. | Caibi | 29250 | Windows 10(19045.2965; AtlasOS 0.3.2) | i7-14700F | RTX 4060 |  |
| 5. | iwbtvb | 22800 | Windows 11 | i9-12900KF | RTX 3090 |  |
| 6. | Fridge | 17118 | Windows 10 |  Ryzen 7 9700X |  RTX 3070 TI |  32GB DDR5 |
| 7. | Vanyilla | 13531 | Windows 11 | Ryzen 9 9950X | RTX 4090 |  |
| 8. | Sam | 11000 | Windows ?? | Ryzen 9 5950X | RTX 3090 |  |
| 9. | caibi | 10243 | Windows 11(26100.4946; Home Edition) | i5-11300H | Intel Iris Xe | 2x8GB SODIMM_DDR4-3200 @ 3200MT/s C20 |
| 10. | owobred | 10032 | Windows 11 |  Ryzen 9 9950X |  RX 9070 XT |  2x32GB DDR5-6400 |
| 11. | Gerfantry | 9181 | Windows 11 | Ryzen 7 5800X | RTX 3080 |  |
| 12. | Toman | 8488 | Windows 11 |  Ryzen 9 5900X |  RTX 3090 |  128GB DDR4-3200 |
| 13. | Cloudburst | 7881 | Tiny 11 | Ryzen 7 5800XT | RTX 3060 | 2x16GB DDR4 2933MT/s |
| 14. | NihiloFixy | 7193 | Windows 11 | Ryzen 5 5500 | GTX 750 TI |  |
| 15. | Superbox | 5700 | Windows10 debloated | i5-8265U | UHD Graphics 620 |  |
| 16. | Rena | 5355 | Windows 11 |  Ryzen 7 9800X3D |  RX 9070 XT |  32GB DDR5-6000 |
| 17. | Adesi | 0 | Windows ?? | Ryzen 9 5950X | RTX 4080 |  |
| 18. | Quack | 0 | Windows 10 | Threadripper 3990X 64C | TITAN V | 8x32GB DDR4-3200C16 @ 3200MT/s C16 |

# Leaderboard (MacOS)

| # | Name | FPS | OS | CPU | GPU | RAM |
|---|------|-----|----|-----|-----|-----|
| 1. | Vanyilla | 6034 | MacOS | M4 Pro | - |  |

