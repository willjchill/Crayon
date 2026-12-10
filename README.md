# Crayon
## Hardware-Accelerated Ray Tracing Core

**EC551 Final Project · Team "Burnt Out Grad Students"**

William Desueza · Thinh Nguyen · Fadi Kidess · Mevlut Gundogan

### Description

Ray tracing is a rendering technique that follows simulated rays of light through a 3D scene. Games and animation use it for realistic lighting, reflections, and shadows. CPUs and GPUs struggle with this workload, so the market relies on dedicated, power-hungry hardware such as NVIDIA's RT Cores, which are a poor fit for phones and other mobile devices. We built *Crayon*, a low-power ray tracing accelerator in Verilog, prototyped on an Artix-7 FPGA; running at 96 MHz on an estimated 1.8 W, it renders frames up to **3.5x faster than our single-threaded CPU baseline**, and its images match the software reference with a mean squared error below 10⁻⁴.

---

### YouTube Demo

**Video:** https://www.youtube.com/watch?v=SkuoHSs-9nU

**Title**

```text
Introducing Crayon: Our FPGA-based Ray Tracing Accelerator for Mobile Devices
```

**Group members**

```text
William Desueza, Thinh Nguyen, Fadi Kidess, Mevlut Gundogan
```

**Description**

```text
Crayon is a ray tracing accelerator that we designed in Verilog and prototyped on a Nexys A7 (Artix-7) FPGA, exploring the kind of low-power ray tracing core a mobile device could use. A Unity app on a laptop sends a 3D scene to the board over USB, the FPGA traces every ray for every pixel at 96 MHz, and the finished frame is compared pixel by pixel against our C# software reference. The hardware renders up to 3.5x faster than a single CPU thread on about 1.8 W, with a mean squared error below 0.0001 against the software image.
```

---

### Contents

1. [Introduction](#1-introduction)
2. [Unity C# Baseline Code](#2-unity-c-baseline-code)
3. [Architecture](#3-architecture): [UART protocol](#31-uart-protocol), [Crayon modules](#32-crayon-modules), [Verification](#33-verification), [Results](#34-results)
4. [How To Use](#4-how-to-use)
5. [Team Contributions](#5-team-contributions)
6. [AI Usage](#6-ai-usage)

---

### 1. Introduction

In the real world, we see an object's color and brightness because rays leave light sources, bounce off surfaces, and reach our eyes. A ray tracer runs this physics in reverse: it shoots rays out of the "eye" (the camera in the scene) and follows how they bounce. Starting from the camera is far more efficient than starting from every light source, because only the rays that reach the camera affect the image.

| | |
| :---: | :---: |
| ![Sample scene](FPGA/docs/render_sample_scene.png) | ![Glowing orb](FPGA/docs/render_glowing_orb.png) |
| *Sample scene* | *Glowing orb* |
| ![Light in a cup](FPGA/docs/render_light_in_a_cup.png) | ![Bust](FPGA/docs/render_bust.png) |
| *Light in a cup* | *Bust* |

Ray tracing has five main stages:

1. **Primary ray generation.** Shoot a white ray from the camera through the center of each pixel. The camera's field of view and the resolution set the ray directions. Optionally, a small random **jitter** varies each ray's direction slightly. Rays that always pass through the exact pixel center produce jagged edges, and jitter smooths them out.
2. **Collision detection.** Every mesh in the scene is built from triangles, the simplest shape that can approximate any 3D surface. The **Möller–Trumbore** algorithm tests whether a ray hits a triangle. Testing every triangle for every ray is O(N), so we organize the triangles into a **bounding volume hierarchy (BVH)**: a tree of nested boxes. When a ray misses a box, the ray tracer skips every triangle inside it, and finding the closest hit drops to roughly O(log N). In our demo scene this means about 12 triangle tests per pixel instead of 376.
3. **Shading.** The hit material's properties (the color it reflects, and the light it emits if it is a light source) update the ray's color. A shadow ray toward a light checks whether the hit point is directly lit.
4. **Bounce.** The surface normal, the incoming direction, and the material's smoothness decide where the ray goes next. A smooth surface reflects like a mirror, and a rough one scatters the ray in a wider random cone. Each ray bounces up to a user-chosen number of times.
5. **Rendering.** Each pixel averages many random samples (**Monte Carlo sampling**) to produce a clean final image. Every sample is independent, so this stage is easy to parallelize.

To summarize, here is the core dataflow of our ray tracing algorithm:

```mermaid
flowchart TD
    S([Start frame]) --> A[Load scene and build BVH]
    A --> B["(1) Generate primary ray for a pixel"]
    B --> C["(2) Traverse BVH: find closest triangle hit"]
    C --> D{Hit a surface?}
    D -- No --> E[Add background light]
    D -- Yes --> F["(3) Shade: add emitted light, tint by surface color, cast shadow ray"]
    F --> G{"(4) Bounces left?"}
    G -- Yes: reflect ray --> C
    G -- No --> H["(5) Accumulate sample into pixel"]
    E --> H
    H --> I{More samples / pixels?}
    I -- Yes --> B
    I -- No --> J([Display frame])
```

---

### 2. Unity C# Baseline Code

Before writing any Verilog, we built **FakePGA**, a complete software ray tracer in Unity C#. It serves as the golden reference for the hardware. Its per-ray code does not depend on Unity, so the same files are compiled into the Unity app *and* into the test tools that check the FPGA, which gives both sides identical inputs.

```text
Assets/Scripts/
├── Components/              Unity scripts attached to objects in the scene
│   ├── FakePGA.cs               software ray tracer (top level); gathers the scene; exports it for the FPGA
│   ├── RTTraversalDemo.cs       the demo: FPGA and FakePGA rendering the same view side by side
│   ├── RTTraversalDemoUI.cs     demo menu, timing bar, and image views
│   ├── DemoScenes.cs            built-in scene presets (Cornell box, smoothness spheres, simple)
│   ├── DemoStyle.cs             demo colors, fonts, and drawing helpers
│   ├── BVH.cs                   builds the scene's BVH for FakePGA
│   ├── RTObject.cs              marks a mesh for ray tracing
│   ├── MaterialBox.cs           material table (index 0 = background)
│   └── CamControl.cs            fly camera (right mouse + WASD/QE)
├── Core/                    the ray tracing algorithm, no Unity dependency
│   ├── FakePGACore.cs           per-ray algorithm: primary rays, bounces, shading, shadow rays
│   ├── BvhCore.cs               BVH construction and closest-hit traversal
│   ├── RtSampling.cs            deterministic random numbers (mirrored bit for bit in the RTL)
│   ├── Data/                    scene, triangle, material, node, camera, and ray types
│   └── Math/                    intersection math; each file has a matching Verilog unit
│       ├── MollerTrumboreMath.cs    ray/triangle  →  moller_trumbore_q16.v
│       ├── AabbRayMath.cs           ray/box       →  aabb_intersect_q16.v
│       └── ClosestHitMath.cs        nearest hit   →  closest_hit_q16.v
├── Fpga/                    talking to the board
│   ├── FpgaProtocol.cs          UART packet encoder and the FPGA's limits
│   ├── FpgaExport.cs            writes a scene and its reference image to disk for testing
│   ├── FpgaBoardClient.cs       finds the board and runs renders on a background thread
│   ├── FtdiLink.cs              fast USB link through FTDI's driver (1 ms latency)
│   ├── WinSerialPort.cs         fallback: plain Windows COM port
│   └── FpgaJob.cs               runs the Verilator simulation in place of a board
└── Diagnostics/
    └── RenderComparison.cs      MSE, PSNR, and difference heatmap between two images
```

The major pieces:

- **`Core/`** is the algorithm from Section 1. `FakePGACore.TracePixel` traces one pixel through every bounce, and `BvhCore` builds the BVH by sorting triangles along a Morton (space-filling) curve and then walks it nearest box first. Every random number is a hash of the pixel, seed, and bounce (`RtSampling`), so a seed reproduces an image exactly and the FPGA can generate the very same "random" rays.
- **`Components/`** connects the algorithm to Unity. `FakePGA` collects the triangles and materials from the scene, and `RTTraversalDemo` drives the side-by-side FPGA vs. CPU comparison, optionally across every CPU core.
- **`Fpga/`** turns a scene into UART packets (`FpgaProtocol`) and sends them to the board, through the fast FTDI driver when it is installed and a regular COM port otherwise.

---

### 3. Architecture

Each ray can be traced independently of every other ray, and Crayon is built around that fact. Instead of tracing one pixel at a time, the core keeps a pool of rays in flight and feeds them through deeply pipelined hardware for each stage of the dataflow. Arbiters track each ray's state and send it to the next stage it needs: traversal to find a hit, then shading to color it and aim the next bounce. Only the BVH is built on the PC, because tree construction suits a CPU. The PC sends the finished tree to the FPGA once, and the FPGA keeps it in on-chip memory for the whole render.

The PC runs our Unity application (or the prebuilt Windows x86 binary). It provides the GUI for trying out the ray tracer, sends the scene to the FPGA, and reports timing and accuracy metrics.

```mermaid
flowchart LR
    subgraph PC["Laptop (Unity)"]
        U[Scene + camera] --> B[Build BVH]
        B --> P[Encode packets]
        V[Display + metrics]
    end
    subgraph FPGA["Nexys A7 FPGA @ 96 MHz"]
        R[uart_parser] --> M[(Scene BRAM:<br/>BVH, triangles, materials)]
        M --> C[RT Core]
        C --> F[(Frame buffer)]
    end
    P -- "① scene, sent once" --> R
    P -- "② render command" --> R
    F -- "③ final pixels only" --> V
```

Everything uses the board's USB-UART at 12 Mbaud. The scene goes in once, the FPGA renders the whole frame, and only the finished pixels come back. The main constraint is memory: the entire scene and frame buffer must fit in the FPGA's ~5 Mbit of block RAM, which caps scene size and resolution.

![RT Core dataflow](FPGA/docs/dataflow.gif)

#### 3.1. UART Protocol

The host and FPGA exchange short commands over an 8N1 serial link. Every command starts with the sync byte `A5`. Multi-byte fields are little-endian, and all geometry and colors are signed **Q16.16 fixed point**. [`FpgaProtocol.cs`](Assets/Scripts/Fpga/FpgaProtocol.cs) builds the packets on the host, and [`uart_parser.v`](FPGA/FPGA.srcs/sources_1/new/system/uart_parser.v) decodes them on the FPGA.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> LoadScene: A5 5A
    LoadScene --> Idle: all records received (load_done)
    Idle --> Render: A5 5E (scene ready)
    Render --> Idle: frame done
    Idle --> Idle: A5 5F read frame / A5 60 status
```

| Command | Payload | Response |
| --- | --- | --- |
| `A5 5A` **load scene** | node count N (u16), triangle count T (u16), material count M (u8), then the records | none (the FPGA then builds its light list) |
| `A5 5E` **render** | camera origin, forward, right, up; radians per pixel; width, height; bounces; flags (shadow rays); seed; samples per pixel (64 bytes) | none |
| `A5 5F` **read frame** | none | width × height × {R, G, B} |
| `A5 60` **status** | none | status byte + cycle count of the last render |
| `A5 5B` / `5C` / `5D` **fetch** | node / triangle / material address | that record (used for testing) |

A scene load is `2 + 5 + 40N + 76T + 25M` bytes: 40 bytes per BVH node, 76 per triangle, and 25 per material. **Design tradeoff:** the FPGA stores the whole scene, so the scene crosses the link only once. Every render after that sends just the 64-byte render command, and the only large transfer is the frame coming back.

| FPGA limit | Value |
| --- | --- |
| BVH nodes / triangles / materials | 4,095 / 2,047 / 16 |
| Pixels per frame | 16,384 (e.g. 128 × 128), at most 256 per side |
| Bounces / samples per pixel | 7 / 256 (samples are summed and averaged on the chip) |

#### 3.2. Crayon Modules

```text
top                                  board top level: clock, reset, LEDs
├── uart_rx, uart_tx                 serial pins ↔ bytes (8N1)
└── rt_system                        everything behind the UART
    ├── uart_parser                  decodes commands into packets
    ├── bvh_mem, tri_mem, mat_mem    scene stored in block RAM
    └── rt_core                      the ray tracing accelerator
        ├── rt_scheduler             32 ray slots; round-robin arbiters pick who goes next
        ├── rt_traversal             BVH closest-hit engine with a stack per ray
        │   ├── aabb_intersect_q16 ×2    ray/box tests for both children of a node
        │   ├── moller_trumbore_q16      ray/triangle test
        │   └── closest_hit_q16          keeps the nearest hit
        ├── rt_shade                 makes rays and shades hits, one new ray every clock
        │   ├── rt_hash ×3               random numbers (identical to RtSampling)
        │   ├── rt_normalize3 ×3         vector normalization
        │   └── rt_perturb               random cone jitter for rough surfaces
        ├── rt_light_builder         finds emissive triangles after each scene load
        ├── rt_mat_cache             decoded materials, 4 read ports
        └── rt_frame_accum           frame buffer: sums samples, returns the average
```

Inside the RT Core, every ray loops through the same steps: **make a ray → find its hit → color it → back to "find hit" for each bounce**, and finally save its color.

- **Scheduler (`rt_scheduler`).** Holds 32 rays at a time, each in its own slot with its current direction and the color gathered so far. Alone, a ray would sit idle for tens of clocks waiting on a pipeline result. With 32 rays in flight, some ray is almost always ready, so both pipelines stay busy. When several rays want the same unit on the same clock, round-robin arbitration picks one, so no ray waits forever.
- **Traversal unit (`rt_traversal`).** Answers "what did this ray hit?" It tests two child boxes per clock, tests one triangle per clock, and keeps a stack of unvisited nodes for each ray. Each ray's inverse direction is computed once and reused for every box test.
- **Shading unit (`rt_shade`).** A single pipeline that accepts a new ray every clock and performs four steps:
  1. **Glow:** if the surface is a light, add its light.
  2. **Color:** tint the ray by the surface color.
  3. **Shadow ray:** check whether this point can see a light.
  4. **Bounce:** reflect the ray, randomly within a cone for rough surfaces.
- **Frame buffer (`rt_frame_accum`).** Adds each finished sample to per-pixel sums, so the host reads back one averaged frame no matter how many samples were rendered.

All arithmetic is fixed point and built from shared blocks in `arith/`: pipelined DSP multipliers, plus reciprocal and reciprocal square root units (a table lookup followed by Newton–Raphson refinement).

#### 3.3. Verification

Every test compares our Verilog against FakePGA, the C# reference, simulated with **Verilator**. Verilator compiles the RTL to C++, which made it easy to drive the hardware with the same scenes, cameras, and seeds the C# code uses.

```mermaid
flowchart LR
    S[Same scene, camera, seed] --> A[FakePGA<br/>C# reference]
    S --> B[Our Verilog<br/>simulated in Verilator]
    A --> C{Compare<br/>pixel by pixel}
    B --> C
    C -->|MSE < 0.002| P([PASS])
```

- **Unit tests:** the box test, triangle test, closest-hit update, and ray jitter, each checked against its C# counterpart with a new case fed in every clock.
- **UART loading:** fills every scene memory through the real UART and reads it back.
- **Full frames:** three scenes rendered end to end and compared with FakePGA.
- **Netlist check:** replays a recorded render into the *synthesized* traversal engine, clock by clock. This test caught a Vivado bug: with hierarchy flattening enabled, the design passed simulation but lost about 30% of hits on the board. Synthesis now keeps the hierarchy (`-flatten_hierarchy none`).

Run the whole suite with `.\FPGA\testcases\run_all.ps1`. See [FPGA/testcases/README.md](FPGA/testcases/README.md) for details on each test.

#### 3.4. Results

**Speed and accuracy** (same frame on the CPU and the FPGA):

| Renderer | Time per frame | FPGA speedup |
| --- | --- | --- |
| FakePGA, 1 CPU thread | 98 ms | **3.5x** |
| FakePGA, 4 CPU threads | 31 ms | 1.1x |
| **Crayon FPGA @ 96 MHz** | **28 ms** | — |

The FPGA image matches FakePGA with an MSE of 6.3×10⁻⁵, well under the 0.002 pass threshold. On our full Unity demo scene (896 triangles, 34 samples per pixel), the FPGA renders the frame in 75 ms with an MSE of 7×10⁻⁶ and **zero** pixels off by more than 0.1.

**FPGA resources** (Nexys A7-100T, `xc7a100tcsg324-1`, 96 MHz build):

| Resource | Used | Utilization |
| --- | --- | --- |
| Slice LUTs | 41,095 / 63,400 | 65% |
| Slice registers | 29,478 / 126,800 | 23% |
| Block RAM tiles | 121.5 / 135 | 90% |
| DSP48 slices | 237 / 240 | 99% |
| On-chip power (Vivado estimate) | 1.83 W | |

Timing closure was the biggest challenge: ray tracing has many long arithmetic paths. We raised the clock from 75 to 96 MHz and the UART from 3 to 12 Mbaud. The chip is now almost full (99% of DSPs, 90% of block RAM), so a larger FPGA is the natural next step for bigger scenes.

---

### 4. How To Use

#### Requirements

| For | You need |
| --- | --- |
| Running the demo | A Windows x86 PC, and a **Nexys A7-100T** (or Nexys 4 DDR) board with an Artix-7 FPGA, connected over USB |
| Editing the Unity project | [Unity Hub](https://unity.com/download) with Unity **6000.3.25f1** |
| Building / flashing the FPGA | [AMD Vivado](https://www.xilinx.com/support/download.html) (tested with 2024.2) with Artix-7 support |
| Running the simulation tests | [.NET SDK 10](https://dotnet.microsoft.com/download) and [Verilator](https://www.veripool.org/verilator/) (e.g. through MSYS2 UCRT64) |
| Fastest USB link (optional) | FTDI D2XX driver (`ftd2xx.dll`); without it, the demo falls back to a regular COM port |

#### Option A: Run the prebuilt demo (no Unity needed)

1. Clone the repository:

   ```powershell
   git clone https://github.com/willjchill/Crayon.git
   cd Crayon
   ```

2. Flash the FPGA (see [Flash the FPGA](#flash-the-fpga) below).
3. Unzip [`Build.zip`](Build.zip) and run `Build\Crayon.exe`:

   ```powershell
   Expand-Archive Build.zip -DestinationPath .
   .\Build\Crayon.exe
   ```

#### Option B: Open the project in Unity

1. Clone the repository as above.
2. In Unity Hub, choose **Add → Add project from disk** and select the cloned `Crayon` folder. Open it with Unity 6000.3.25f1.
3. Open `Assets/Scenes/TI_Shading_Demo.unity` and press **Play**.

#### Flash the FPGA

A prebuilt 96 MHz bitstream is committed, so you don't need to synthesize anything. Plug the board in by its PROG/UART USB port and run:

```powershell
vivado -mode batch -source FPGA/vivadoBitstream.tcl -tclargs --bitstream FPGA/bitstream/top_96MHz.bit
```

Press **BTNC** (reset) once afterwards. To keep the design across power cycles, add `--flash` to write it to the board's QSPI flash (set jumper JP1 to **QSPI**).

To synthesize, implement, and generate the 96 MHz bitstream yourself (about 15 minutes; output goes to `FPGA/output/`):

```powershell
vivado -mode batch -source FPGA/vivadoSynth.tcl -tclargs --clk_hz 96000000 --baud 12000000
vivado -mode batch -source FPGA/vivadoBitstream.tcl -tclargs --bitstream FPGA/output/top.bit
```

#### Using the demo

When the demo starts, the menu lets you pick a scene (the Unity scene objects, Cornell box, smoothness spheres, or simple), the resolution, samples per pixel, bounces, and whether FakePGA runs on one CPU thread or all of them. The board is detected automatically. Press **Enter** to start. The top bar shows the FPGA's time per frame, FakePGA's time, and the speedup.

| Control | Action |
| --- | --- |
| Right mouse + move | Look around |
| W A S D / Q E | Move / down and up (hold Shift for speed) |
| Space | Switch between the FPGA and FakePGA image |
| Tab | FPGA and FakePGA side by side |
| H | Difference view between FPGA and FakePGA, with PSNR |
| R | Render the current view again |
| Esc | Open or close the menu |

Without a board, FakePGA still runs, and in the Unity Editor you can switch the FPGA side to the Verilator simulation instead.

---

### 5. Team Contributions

| Member | Contributions |
| --- | --- |
| **Mevlut Gundogan** | Built the FakePGA ray tracing algorithms in Unity C#: BVH optimization, primary and secondary ray generation, ray traversal and intersection (Möller–Trumbore, tree traversal), materials, and shaders |
| **William Desueza** | Built the FPGA RT Core architecture in Verilog: the shading and traversal pipelines, the top-level system with its ray buffer, arbiters, and frame accumulator, and the Verilator regression tests |
| **Thinh Nguyen** | Built the Unity GUI and the Windows x86 binary, the FPGA vs. FakePGA comparison views, and the speedup and accuracy metrics, and polished the UI for the final demo |
| **Fadi Kidess** | Built the API and UART protocol between the PC and FPGA: designed the scene and frame packet structure, wrote the UART parser and rx/tx modules in Verilog, integrated them into the Crayon system, and tested PC–FPGA communication with Python scripts |

---

### 6. AI Usage

We used Claude Opus 5.5 to verify and debug the FPGA architecture. In an agentic workflow, we iterated repeatedly against our hand-written C# FakePGA code as the baseline reference. We also wrote detailed specifications and design documents that set out the requirements for the Crayon architecture. We hand-wrote the UART state machine modules and confirmed that our communication protocol worked before using AI to help build the core processing elements of the RT Core. Finally, we used AI to clean up the Unity codebase and to improve the UI and demo structure for the final product.

Thank you to everyone on the team for making this ray tracing accelerator a reality. We hope you find it as cool as we did!
