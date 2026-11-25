# Implementation Plan: Real-Time 3D Virtual Clothing Try-On

Last updated: 2026-11-25. Companion documents: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (technical design) and [`TASKS.md`](TASKS.md) (task checklist).

## 1. Summary

The browser tracks the user with MediaPipe and fits an approximate 3D body: a rig plus collision capsules. A native C++ solver built on NVIDIA PhysX `PxDeformableSurface` simulates a low-resolution garment mesh against that body. The browser maps the simulated mesh onto a high-resolution textured garment and composites it over the webcam with depth-based occlusion.

Physics runs first offline in Google Colab on recorded pose sequences. Its output is replayed in the browser, and only after that does the solver move to a dedicated GPU server for live use. Raw video never leaves the device. Only pose, body dimensions and garment IDs are sent to the server.

Work proceeds in order: Step 0 (setup), M1 (tracking), M2 (garment asset), M3 (body fitting), M4 (PhysX in Colab), M5 (replay), M6 (live service), M7 (compositing), M8 (optimization). Each milestone has a measurable exit gate and must pass it before the next one depends on it.

---

## 2. Inspection findings

### 2.1 This repository

`virtual-try-on-2/` is empty and is not a git repository. Everything in this plan is new code.

### 2.2 Earlier prototype: `../virtual-try-on-platform/`

This earlier prototype is a Vite + TypeScript app using `three@0.187.0` and `@mediapipe/tasks-vision`. It is a 2D overlay plus an experimental 3D try-on with runtime auto-rigging. It stays untouched. The useful modules are ported into the new Next.js frontend.

| Prototype file | What it does | Use in this project |
|---|---|---|
| `app/src/camera.ts` | Device selection, auto-reconnect | Port into `useWebcam` (drop phone-specific naming) |
| `app/src/tracker.ts` | PoseLandmarker in VIDEO mode on the GPU delegate, world landmarks, selfie segmentation | Port to `lib/pose/poseTracker.ts` |
| `app/src/one-euro.ts` | One Euro filter, allocation-free | Port as-is to `lib/pose/oneEuro.ts` |
| `app/src/body-state.ts` | Tracking states with hysteresis (none, partial, too close, too far, sideways, tracked) | Port to `lib/pose/trackingState.ts` |
| `app/src/three/pose.ts` | Lifts landmarks to 3D, chest quaternion, arm swing | Reference for joint rotation. It works in orthographic pixel space; the new code uses metric camera space |
| `app/src/three/rig.ts` | Auto-rigs any garment GLB at load time | Reference only. Rigging moves offline to Blender |
| `app/src/three/try-on.ts` | Depth-only head and neck occluders, orthographic camera | Reference for depth proxies |
| `app/tools/prepare-model.mjs` | glTF-Transform: bake transform, weld, simplify | Reference for `tools/mesh_processing` |
| `app/tools/garment-prep/prepare.py` | Background removal with rembg `birefnet-general` (MIT) | Reuse to cut out product photos for texturing |
| `app/tools/launch.mjs` and motion test clips | Playwright plus Chrome fake-camera runs | Reuse the approach for e2e tests |
| `spike/benchmark/` | FPS, latency and stability measurement | Reference for instrumentation |

Not reused: the 2D WebGL warp renderer (`render/`), the Decart realistic mode and the 2D garment editor.

Performance the prototype measured on this PC, from `PROGRESS.md`:

- Pose full plus selfie segmentation on the GPU delegate at 720p: 29.4 fps.
- Multiclass segmentation: 10.6 fps, too slow to run every frame.
- Hand landmarker: 27–36 ms per frame.
- Camera latency through the phone-as-webcam bridge: median 116.7 ms. This alone is above the 100 ms end-to-end target.

### 2.3 Existing garment models (inspected 2026-11-25)

Weld tolerance was 0.1 mm. A boundary loop is a connected set of open edges.

| File | Source / license | Verts (welded) | Tris | Skin | Textures | Non-manifold edges | Boundary loops | Verdict |
|---|---|---|---|---|---|---|---|---|
| `Coat leather.glb` | Tripo AI; license unknown | 28,238 (9,307) | 18,233 | none | 1 | 259 | 102, fragmented; largest 68, 65, 34, 21 edges | **Fails.** Fragmented, non-manifold, solid-like (bbox 0.84 × 1.0 × 0.51), with no clean neck, cuff or hem openings. This is why it looks stuck to the front of the user. |
| `coat_leather_3d_model_free.glb` | Same geometry as above | identical | identical | none | 1 | 259 | 102 | **Fails.** Duplicate of the file above. |
| `hoodie.glb` | Sketchfab, "Hoodie" by yogaminggames, CC-BY-4.0 | 205,392 (189,004) | 375,606 | none | **0** | 12 | 10 (485, 454, 366, 315, 315, 214, 89, 89, 42, 42) | **Partial.** It has real openings, but its units are not metres (bbox 127.7 × 79.6 × 44.1), it is 100× too dense for simulation, and it has no texture or skin. It is also a hoodie, not a T-shirt. Use it only as a pipeline test asset. |

Conclusion: no simulation-ready T-shirt exists. M2 must produce one.

### 2.4 Development machine

- **Has:** Intel UHD 630 graphics (no NVIDIA GPU), Node 22.22, pnpm 11.13, Python 3.14, GCC 15.2, Docker 29.5, git 2.53.
- **Missing:** Blender, CMake, Clang, the CUDA toolkit and an NVIDIA driver.
- **Consequence:** PhysX GPU code cannot run locally. All PhysX work runs in Colab (M4) or on a rented GPU VM (M6).

---

## 3. Verified platform facts

Facts were checked against official sources on 2026-11-25. Section 3.5 lists what must be re-checked against the headers of the pinned commit.

### 3.1 NVIDIA PhysX SDK

| Fact | Source |
|---|---|
| Latest tagged SDK release: `110.3-omni-and-physx-5.9.1` (2026-10-27). `main` CHANGELOG top section is **v5.13.0**. Tag `ovphysx-0.8.0` (2026-11-13) maps to PhysX SDK 5.13.0 | [GitHub tags](https://github.com/NVIDIA-Omniverse/PhysX/tags), [CHANGELOG](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/refs/heads/main/physx/CHANGELOG.md), [README](https://github.com/NVIDIA-Omniverse/PhysX) |
| `PxDeformableSurface` (cloth and shells) was added in 5.5.0 | CHANGELOG v5.5.0 |
| Particle cloth (`PxParticleCloth`, `PxParticleClothBuffer`, `PxParticleClothCooker`) was deprecated in 5.4.0 and **removed in 5.9.0**: "Use PxDeformableSurface as a replacement for cloth simulation." The legacy `PxCloth` was removed in 4.0 | CHANGELOG v5.4.0, v5.9.0, v4.0 |
| Deformable-surface-vs-surface collision, **including self collision**, "was not implemented" until the fix in **5.12.0**. Vertex-to-vertex attachments between deformables arrived in 5.12.0 | CHANGELOG v5.12.0 |
| Since 5.11.0, deformables are solved for velocity only, so `minVelocityIters` matters. Since 5.12.0, `PxDeformableAttachment::updatePose()` is ignored while the simulation is running | CHANGELOG v5.11.0, v5.12.0 |
| Deformables are **GPU-only** with no CPU fallback. They need `PxSceneFlag::eENABLE_GPU_DYNAMICS` and `PxBroadPhaseType::eGPU` | [Deformable overview](https://nvidia-omniverse.github.io/PhysX/physx/latest/docs/DeformableBodyOverview.html), [PxDeformableSurface API](https://nvidia-omniverse.github.io/PhysX/physx/latest/_api_build/classPxDeformableSurface.html) |
| Material parameters: Young's modulus, Poisson's ratio, thickness, bending stiffness, bending damping, elasticity damping, dynamic friction | [PxDeformableSurfaceMaterial](https://nvidia-omniverse.github.io/PhysX/physx/latest/_api_build/classPxDeformableSurfaceMaterial.html) |
| Surface controls: `setSolverIterationCounts`, `setNbCollisionSubsteps`, `setNbCollisionPairUpdatesPerTimestep`, `setSelfCollisionFilterDistance`, `setLinearDamping`, `setMaxLinearVelocity`, `setMaxDepenetrationVelocity`, settling and sleep thresholds. Self collision is toggled with `PxDeformableBodyFlag::eDISABLE_SELF_COLLISION` | API page, CHANGELOG v5.5.0 and v5.9.0 |
| Readback: `getPositionInvMassBufferD()` returns a device `PxVec4` buffer per vertex, with inverse mass in w. Writes must be followed by `markDirty(PxDeformableSurfaceDataFlag::…)` and are not allowed between `simulate()` and `fetchResults()` | API page |
| Attachments are created with `PxPhysics::createDeformableAttachment()`. Element filters are created with `createDeformableElementFilter()` | CHANGELOG v5.5.0, [PxDeformableAttachment](https://nvidia-omniverse.github.io/PhysX/physx/latest/_api_build/classPxDeformableAttachment.html) |
| Linux build requirements: Ubuntu 22.04 or 24.04, glibc ≥ 2.31, Clang (x86-64; tested Clang 14 and 18, GCC 11.4 and 13.2), C++14, CMake ≥ 3.21, Python ≥ 3.5, curl, **CUDA Toolkit 12.8**, a **Volta (sm_70) or newer GPU**, and a driver compatible with CUDA 12.8. Pascal support was removed in 5.5.0 | [README_LINUX](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/documentation/platformreadme/linux/README_LINUX.md) |
| Build: run `physx/generate_projects.sh <preset>`. Presets live in `physx/buildtools/presets/public/`; output goes to `compiler/<preset>-<build-type>`. Switches include `PX_GENERATE_GPU_PROJECTS`, `PX_GENERATE_GPU_REDUCED_ARCHITECTURES` and `PX_BUILDSNIPPETS`. GPU binaries are downloaded on demand by packman | [BuildingWithPhysX](https://nvidia-omniverse.github.io/PhysX/physx/latest/docs/BuildingWithPhysX.html), physx/README.md |
| License: `physx/` source is **Apache 2.0** (changed in 5.11.0). The root `LICENSE.md` still says BSD-3, which looks stale. The terms of the downloaded GPU binaries must be checked before commercial use | [physx/LICENSE.md](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/LICENSE.md), CHANGELOG v5.11.0 |
| Docs inconsistency: the docs site overview still says deformable surfaces are "under active development and will be introduced in an upcoming release", while the CHANGELOG and API pages show them shipped. **Ground truth is the headers and snippets of the pinned commit.** | Deformable overview vs CHANGELOG |

**PhysX version decision:**

- **Primary:** pin tag `ovphysx-0.8.0`. Its `physx/` is SDK 5.13.0, which is needed for working surface self collision. Before use, verify that the top section of `physx/CHANGELOG.md` at that tag is v5.13.0.
- **Fallback:** tag `110.3-omni-and-physx-5.9.1`, with self collision disabled and the gap documented.
- Record the commit SHA in `docs/PHYSX_SETUP.md` and in every `build-info.json`.

### 3.2 Google Colab ([FAQ](https://research.google.com/colaboratory/faq.html))

- Prohibited on all runtimes: "file hosting, media serving, or other web service offerings not related to interactive compute", "connecting to remote proxies", and containerization used to get around anti-abuse policies.
- Prohibited on free runtimes: SSH and remote desktops, "bypassing the notebook UI to interact primarily via a web UI", and distributed workers.
- Runtimes run at most 12 hours (24 hours on Pro+). GPU types vary and are "not guaranteed".
- **Consequence:** Colab is used only for batch experiments on recorded poses: no tunnels, no WebSocket server, no hosting. Live mode needs a separate GPU VM.
- GPU fit: T4 (sm_75), L4 (sm_89) and A100 (sm_80) meet the Volta+ requirement. P100 (sm_60) and K80 do not.

### 3.3 MediaPipe Tasks Vision ([Pose Landmarker web](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker/web_js), [Image Segmenter](https://ai.google.dev/edge/mediapipe/solutions/vision/image_segmenter))

- **Package and API:** package `@mediapipe/tasks-vision`. Use `runningMode: "VIDEO"`, call `detectForVideo(frame, timestampMs)` with monotonic timestamps, and set `delegate: "GPU"`.
- **Pose output:** 33 `landmarks` (normalized x and y, z relative to the hip midpoint), 33 `worldLandmarks` (metres, origin at the hip midpoint), and per-landmark `visibility` and `presence`. Segmentation masks are optional.
- **Multiclass selfie segmenter:** 256×256 input with classes 0 background, 1 hair, 2 body-skin, 3 face-skin, 4 clothes, 5 others. Class 2 (body-skin) is the arm-skin signal used for occlusion.

### 3.4 SMPL / SMPL-X ([SMPL license](https://smpl.is.tue.mpg.de/modellicense.html), [SMPL-X license](https://smpl-x.is.tue.mpg.de/modellicense.html))

- Non-commercial research use only. Commercial use is licensed through Meshcapade.
- **Consequence:** the MVP uses its own capsule body. SMPL stays a later, license-gated investigation.

### 3.5 Still to verify against the pinned headers (task T4.5)

These are verified in M4 before any code depends on them:

- the exact `createDeformableSurface` signature;
- triangle-mesh cooking parameters for deformable surfaces;
- the mass distribution helper (`PxDeformableSurfaceExt`);
- the device-to-host copy call on `PxCudaContextManager`;
- the fields of `PxDeformableAttachmentData`;
- which rigid geometries collide with surfaces (sphere, capsule, box, convex, convex core);
- determinism options;
- the names of the official deformable-surface snippets.

---

## 4. Technology map: what is used for what, and where

| Technology | Used for | Location | Runs on |
|---|---|---|---|
| Next.js (App Router) + React + TypeScript | App shell, `/try-on` and `/viewer` pages | `frontend/app/` | Browser (dev: `next dev`) |
| WebRTC `getUserMedia` | Webcam capture (1280×720 at 30 fps) | `frontend/hooks/useWebcam.ts` | Browser |
| `requestVideoFrameCallback` | Per-frame timestamps; drives tracking at camera rate | `frontend/lib/pose/frameLoop.ts` | Browser |
| MediaPipe Pose Landmarker (VIDEO, GPU) | 33 image and world landmarks plus confidence | `frontend/lib/pose/` | Browser (WASM + WebGL) |
| MediaPipe Image Segmenter (selfie binary, multiclass at reduced rate) | Person mask and arm-skin mask for occlusion | `frontend/lib/rendering/masks.ts` | Browser |
| One Euro filter + tracking state machine | Smoothing, confidence filtering, tracking-loss detection | `frontend/lib/pose/` | Browser |
| Body fitting (own code) | Torso frame, joint rotations, root translation, proportions, calibration | `frontend/lib/body/` | Browser |
| Three.js + React Three Fiber + Drei | 3D scene, GLB loading (`useGLTF`), cameras, debug helpers, `/viewer` orbit view | `frontend/components/TryOnScene.tsx`, `GarmentRenderer.tsx` | Browser (WebGL2) |
| Zustand | UI and app state (camera, tracking, garment, physics, debug). High-rate data stays in refs, not React state | `frontend/lib/store/` | Browser |
| Web Worker | WebSocket I/O, binary decode, interpolation buffer | `frontend/lib/transport/worker.ts` | Browser |
| Binary protocol codec | POSE and FRAME messages, replay files | `frontend/lib/transport/`, `backend/app/protocol.py`, `physics-engine/src/Protocol.cpp` | All three |
| Blender (headless, `blender -b -P`) | Repair, normals, UVs, weight transfer, render GLB export | `tools/blender/` | Asset workstation |
| CLO 3D or Marvelous Designer | Sewing patterns, sizing, initial drape on the canonical mannequin | Manual step; sources in `assets/garment-models/<id>/source/` | Asset workstation |
| rembg (`birefnet-general`) | Cut out product photos for textures | `tools/mesh_processing/cutout.py` (ported) | Asset workstation |
| Python + trimesh + numpy + pymeshlab | Asset validation, simulation-mesh remeshing, embedding generation | `tools/asset_validation/`, `tools/mesh_processing/` | Asset workstation, Colab |
| glTF / GLB | High-resolution render mesh with skin and textures | `assets/garment-models/`, `frontend/public/models/garments/` | Browser |
| Raw binary + JSON metadata | Simulation mesh, embedding, attachments, material parameters | `assets/simulation-meshes/`, `assets/metadata/` | Solver and browser |
| NVIDIA PhysX SDK 5.13 (`PxDeformableSurface`, kinematic rigid actors, `PxDeformableAttachment`) | Cloth simulation against body proxies | `physics-engine/` | NVIDIA GPU (Colab, GPU VM) |
| C++17 + CMake + CUDA 12.8 | Native solver library, replay CLI, solver server process | `physics-engine/` | Linux with GPU |
| GoogleTest (via CMake FetchContent) | Native unit tests | `physics-engine/tests/` | Linux |
| Google Colab GPU runtime | Build PhysX, validate the API, batch-simulate recorded poses, benchmark | `notebooks/physx_cloth_simulation.ipynb` | Colab |
| Google Drive (mounted in Colab) | Cache the PhysX build and store exported artifacts between sessions | `/content/drive/MyDrive/vto/` | Colab |
| FastAPI + uvicorn | Gateway: auth, validation, sessions, WebSocket, metrics | `backend/app/` | GPU VM (CPU side) |
| Unix domain socket, length-prefixed frames | Gateway ↔ native solver process | `backend/app/solver_bridge.py`, `physics-engine/src/server/` | GPU VM |
| Docker + NVIDIA Container Toolkit + `nvidia/cuda:12.8` base | Deployable solver and gateway images | `deploy/` | GPU VM |
| Caddy or nginx | TLS termination (`wss://`) | `deploy/` | GPU VM |
| OpenCV (Python) | Webcam intrinsics calibration with a checkerboard | `tools/calibration/` | Local PC |
| Vitest, Playwright (Chrome fake camera), pytest | Unit, e2e and gateway tests | `frontend/`, `backend/tests/` | Local, CI |

---

## 5. Flows (overview)

Diagrams, frames and byte layouts are in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

**F1. Garment asset flow (offline, once per garment)**

1. Product JPGs (front, back, and side if available) and the size chart go into `assets/source-images/<id>/`, with license details in `source.json`.
2. CLO 3D or Marvelous Designer: build the pattern pieces (front, back, sleeves, neck rib) from the size chart, sew them, and drape them on the canonical A-pose mannequin. Export a single-layer, triangulated mesh with UVs.
3. Texture: rembg cut-outs of the photos are projected onto the front and back UV panels and baked to a 2K sRGB texture.
4. Blender: repair, normals, metre scale and canonical orientation, weight transfer from the mannequin rig, then export the render GLB.
5. `mesh_processing`: remesh to a 1,000–3,000 vertex simulation mesh with boundaries kept. Compute the barycentric embedding of each render vertex into the simulation mesh and the attachment vertex sets (neck and shoulder seam). Write `sim.bin`, `embedding.bin` and `<id>.garment.json` with its `simMeshHash`.
6. `asset_validation`: produces a pass/fail report. Inspect the result in the `/viewer` page.
7. Publish: copy the files to `frontend/public/models/garments/<id>/` and to the solver's asset store.

**F2. Calibration flow (per user session)**

1. The user stands about 2 m from the camera in a neutral A-pose with arms slightly out, and holds it for a 3-second countdown.
2. Collect the median shoulder width, torso length, upper-arm and forearm lengths, and hip width from world landmarks. Optionally rescale with the user's height.
3. Derive the proxy radii from those dimensions plus anthropometric ratios. Chest depth is assumed, not observed.
4. Store `BodyDims` and send it in `session.init` (live mode).

**F3. Per-frame browser flow**

1. `requestVideoFrameCallback` delivers the frame and its timestamp.
2. `detectForVideo` returns landmarks and confidence.
3. Confidence filter, then One Euro filter, then tracking state.
4. Convert from MediaPipe frames to the app world frame: metres, Y up, camera at the origin looking along −Z.
5. Body fitting computes the root pose (pelvis) and local joint rotations, which update the rig and proxies.
6. Physics provider:
   - Replay: pick the sim frame by time.
   - Live: send POSE, latest wins, at most 2 in flight. Received FRAMEs go into the interpolation buffer.
7. Garment:
   - With a sim frame, the interpolated root-local sim vertices go through the embedding to the render vertices. Then update normals and apply the current root transform.
   - Without one, fall back to skinning on the rig.
8. Composite: depth-only body proxies, then the garment with mask-based alpha, all on the alpha canvas over the mirrored video.
9. HUD: FPS, latency, tracking status and physics status.

**F4. Physics step flow (Colab replay CLI or live server)**

1. Take the newest pose; older ones are dropped.
2. Compute kinematic targets for each proxy in the root-local frame, interpolated across the fixed substeps.
3. Rotate gravity into the root-local frame.
4. Call `simulate(dt)` and `fetchResults()` at a fixed dt with a capped catch-up count.
5. Copy positions from device to host and pack them as Float32 xyz.
6. Emit a FRAME (live) or append to `frames.bin` (Colab).

**F5. Colab experiment flow**

1. Verify the environment.
2. Install dependencies and clone the pinned PhysX tag.
3. Build, or restore the build cached on Drive.
4. Run the official snippet and our basic validation.
5. Load the garment.
6. Simulate the recorded pose clips.
7. Preview video and penetration metrics.
8. Benchmark.
9. Export a zip of frames, logs, `build-info.json` and `benchmark.json` to Drive. Copy the frames into `frontend/public/replay/` for M5.

---

## 6. Phased steps

Effort figures are rough estimates for one developer and include validation.

```
Step 0 ─► M1 ─► M2 ─► M3 ─► M4B ─► M5 ─► M6 ─► M8
              │            ▲             ▲
              └─► M4A ─────┘             │
                     M3 ─► M7 ───────────┘
```

- **M4A** (PhysX build and basic validation) runs in parallel with M1–M3. It does not integrate garments.
- **M4B** (garment simulation) needs M2 and M3.
- **M7** (compositing) starts after M3 using the skinned garment and merges before M8.

### Step 0: Repository and tooling (0.5–1 day)

1. Run `git init`, add `.gitignore`, and set up Git LFS for `*.glb`, `*.bin`, `*.blend` and `*.zip` under `assets/` and `frontend/public/`.
2. Create the folder structure from spec §15.
3. Scaffold `frontend/` with `create-next-app` (TypeScript, App Router, ESLint). Add `three`, `@react-three/fiber`, `@react-three/drei`, `@mediapipe/tasks-vision`, `zustand`, `vitest` and `@playwright/test`, with **exact versions pinned**.
4. Add a postinstall script that self-hosts the MediaPipe WASM (copied from the package) and the `.task` and `.tflite` models (pinned URLs) under `frontend/public/models/mediapipe/`. Do not load the `@latest` CDN at runtime.
5. Install a pinned Blender release. Create the Python venv for `tools/` (trimesh, numpy, pymeshlab, pytest, rembg).
6. Copy the existing GLBs into `assets/garment-models/_incoming/` with a `source.json` each (origin, license, attribution).

**Exit:** `pnpm dev` serves an empty `/try-on` page, `pnpm test` passes, and `blender -b --version` works.

### M1: Webcam and tracking (3–5 days)

1. `useWebcam`: start and stop, device list, 720p30 constraints, and clear messages for `NotAllowedError`, `NotFoundError`, `NotReadableError` and `OverconstrainedError`.
2. `WebcamView`: video plus overlay canvas aligned with shared object-fit math. Mirroring is CSS-only, on a container that holds both.
3. Port `tracker.ts`, `one-euro.ts` and `body-state.ts`. Run `detectForVideo` on rVFC timestamps with the full model and lite as a fallback.
4. Confidence filtering (visibility and presence thresholds, hold and decay) and tracking-loss detection with hysteresis.
5. `lib/pose/coords.ts`: MediaPipe image and world frames to the app world frame, plus the mirroring rule. Unit-tested.
6. Torso orientation (yaw, pitch, roll from shoulders and hips), arm orientation, and body translation solved from 2D/3D correspondences with default intrinsics (configurable HFOV).
7. Running body proportions: shoulder width, torso length, segment lengths.
8. Debug overlay: landmarks, skeleton, torso axes in the R3F scene, FPS and pose time.
9. Pose recorder: export sequences in `pose-sequence.v1` format (JSON manifest plus binary). Record the test set locally: front, 45°, 90°, back, raised arms, crossed arms, rapid movement. Video stays on the device.

**Exit gate:**

- The camera opens, and the three common errors each show a clear message.
- Pose runs at ≥ 20 fps (target 30) at 720p on this PC.
- Still jitter is ≤ 1.5 px/frame on average after smoothing.
- Torso yaw is within ±15° on the 0°, 45° and 90° clips.
- Tracking loss is flagged in < 500 ms, and recovery takes < 500 ms.
- All 7 clips are recorded.

### M2: Garment asset pipeline and validation (5–10 days; depends on CLO/MD access)

1. Write the asset spec and JSON schema (`docs/ASSET_PIPELINE.md`, `assets/metadata/schema/garment.schema.json`).
2. Build the canonical mannequin and rig in Blender: A-pose, the 13 bones listed in ARCHITECTURE §5, and median adult proportions. Export `assets/body/mannequin.glb` and `body-rig.json`. It is the draping avatar, the source of skin weights and the rest pose shared with the solver.
3. Write `validate_garment.py` (checks in ARCHITECTURE §6.4). Run it on the three existing GLBs and commit the baseline report.
4. Source the T-shirt: front and back photos (side if possible), a size chart, fabric type and license.
5. Pattern, sew and drape in CLO 3D or MD on the mannequin. Export one layer, triangulated, with UVs. If neither tool is available, model a shell in Blender from an offset of the mannequin and cut the openings by hand. It is slower and less realistic.
6. Texture: rembg cut-outs projected onto the front and back panels, baked to 2K sRGB. Add a fabric normal map if available.
7. Blender scripts: clean, merge, normals, metre scale and canonical orientation, weight transfer, render GLB export.
8. `mesh_processing`:
   - Isotropic remesh to 1,000–3,000 vertices with boundaries preserved.
   - Embedding: triangle, barycentric coordinates and normal offset for each render vertex.
   - Attachment sets: neck and shoulder seam vertices taken from the classified boundary loops.
   - Write `sim.bin`, `embedding.bin`, `garment.json` and the SHA-256 `simMeshHash`.
9. `/viewer` page:
   - Render and sim wireframes.
   - Boundary loops coloured by class.
   - Normals and a UV checker.
   - Weight heatmap and embedding error.
   - Mannequin inside the garment, with front, side and back presets.

**Exit gate:** the validator passes on `tshirt-01`:

- 4 classified openings, 0 non-manifold edges, consistent outward normals.
- UVs present and the texture embedded.
- Units in metres, with dimensions within ±3% of the size chart.
- Skin weights normalized, with bone names matching the rig.
- Simulation mesh of 1,000–3,000 vertices.
- Maximum embedding offset < 5 mm.
- Rest-pose clearance ≥ collision thickness against the mannequin proxies.

Also:

- In the viewer, front, side, back and sleeves look correct.
- Texture colour versus the photo is a median ΔE2000 < 5 on sampled patches.
- The baseline report explains the coat failure.

### M3: Body fitting and skinned garment (4–6 days)

1. Runtime body rig in `lib/body/`: the same bones and rest transforms as `body-rig.json`.
2. Calibration UI and logic (flow F2).
3. Joint rotations: swing and twist for each bone from world landmarks. Add joint limits and a confidence fallback that holds the last value and then relaxes to the rest pose.
4. `assets/metadata/body-proxy.json` defines the shapes per bone:
   - chest and abdomen capsules (or a convex hull);
   - shoulder spheres;
   - upper-arm and forearm capsules;
   - a hip capsule;
   - neck and head.
   Radii come from the calibrated body dimensions. **The same file feeds the solver.**
5. Proxy rendering: wireframe in debug mode; otherwise depth-only and invisible.
6. Skinned garment: the render GLB as a `SkinnedMesh` bound to the body skeleton by bone name. Size scaling comes from metadata.
7. `GarmentSelector` with thumbnails, size and colour, plus a reset button. The catalogue lives in `public/models/garments/index.json`.
8. Pose replay player: play the recorded sequences through the same pipeline, for deterministic tests.

**Exit gate:**

- On the recorded clips, the garment follows the torso at 0°, 45°, 90° and from the back. Sleeves follow the arms.
- No bone is transformed twice. A unit test checks this.
- Proxies line up with the arms in the video, within about one capsule radius.
- Calibration takes < 10 s, and body dimensions repeat within ±5% over 3 runs.

### M4: PhysX proof of concept in Colab (6–10 days)

**M4A: build and API validation (parallel with M1–M3)**

1. Notebook sections 1–4. Each one is idempotent and writes to `/content/artifacts`.
2. Environment check:
   - `nvidia-smi`: GPU name, compute capability ≥ 7.0, driver CUDA version ≥ 12.8.
   - `nvcc`, gcc and clang versions.
   - CMake ≥ 3.21 and glibc ≥ 2.31.
   - Ubuntu version, RAM and disk.
   - Stop with a clear message on any mismatch.
3. Dependencies: clang, CMake (via pip if apt's is too old), and the CUDA 12.8 toolkit if missing. Clone PhysX at the pinned tag and record the SHA.
4. Build: list the presets at the pinned commit and pick the Linux Clang GPU preset. Turn on snippets and reduced GPU architectures, and build release and checked. Cache the build tarball on Drive.
5. Run the official deformable-surface snippet. Close every item in §3.5 against the headers and write the results into `docs/PHYSX_SETUP.md`.
6. Minimal `physics-engine`:
   - Set up foundation, physics, CUDA context manager and the GPU scene.
   - Drop a 32×32 cloth square under gravity onto a static sphere, then onto a moving kinematic capsule.
   - Confirm the GPU path: the context is valid, the scene GPU flags are set, and the process shows memory use in `nvidia-smi`.
   - Export the frames.

**M4B: garment simulation (needs M2 and M3)**

7. Load the garment (`sim.bin` and `garment.json`) and validate it on the native side: index bounds, degenerate triangles, hash.
8. Session:
   - Kinematic proxy actors from `body-proxy.json`.
   - Neck and shoulder attachments.
   - Root-local gravity.
   - Rest-pose start with a 0.5 s blend from the rest pose to the tracked pose.
9. `vto_sim_replay` CLI: pose sequence in, `frames.bin` and timings out, for all 7 clips.
10. Visualization: a preview MP4 for each clip, rest-vs-deformed overlay, and penetration statistics against the proxies.
11. Parameter sweep: material, iterations, substeps, collision thickness. The chosen defaults go into `garment.json`.
12. Benchmark:
    - step time (mean and p95), simulation FPS;
    - GPU utilization and memory (NVML);
    - vertex count;
    - penetration and explosion counters;
    - output bytes per frame.
13. Export the zip to Drive.

**Exit gate:**

- **M4A:** the build succeeds at the pinned SHA and the snippet runs. The cloth square falls and comes to rest on the sphere and the capsule, with penetration ≤ thickness + 1 mm. The GPU path is confirmed.
- **M4B:** all 7 clips simulate with no NaN or explosion (vertex speed bounded). Median penetration is ≤ collision thickness. Step time is ≤ 33 ms on a T4, or the gap is documented. A second run reproduces within an RMS of 1 mm, or the nondeterminism is documented.

### M5: Frontend replay integration (3–5 days)

1. Shared decoder for `frames.bin`. It uses the same frame layout as the live FRAME message.
2. `PhysicsProvider` interface, with `ReplayProvider` as the first implementation.
3. Replay player that syncs the pose sequence (root, body and debug) with the simulation frames.
4. Embedding deformation: update the render `BufferGeometry` position attribute in place, update normals, apply the root transform, and keep a correct bounding sphere.
5. Interpolation buffer: linear per vertex between the two frames around the render time, with an adaptive delay.
6. Debug: sim and render wireframe toggles, embedding error view, physics timing.

**Exit gate:**

- All 7 clips replay at ≥ 30 fps render.
- The texture is unchanged and UVs are intact.
- No popping between frames.
- In physics mode the garment is not a `SkinnedMesh`, so skinning cannot be applied twice.

### M6: Live GPU service (6–10 days)

1. `docs/API_PROTOCOL.md` and codecs in TS, C++ and Python, with shared golden test vectors.
2. `vto_sim_server` native process:
   - the solver ABI from ARCHITECTURE §7 over a Unix domain socket;
   - one `PxScene` per session;
   - a latest-wins pose slot;
   - a fixed-step loop;
   - cleanup on exit.
3. FastAPI gateway:
   - `/healthz` and `POST /v1/sessions` (issues a short-lived token);
   - `/ws/sim` with auth;
   - message validation (size, finite floats, ranges, sequence monotonic) and rate limits;
   - a session manager (idle timeout 30 s, heartbeat, cleanup);
   - a supervisor that restarts the solver process;
   - Prometheus-style metrics.
4. Frontend `LiveProvider` and `usePhysicsConnection`:
   - WebSocket in a worker, reconnect with backoff (0.5–8 s), resume within a 10 s grace period;
   - at most 2 messages in flight;
   - timeouts;
   - skinned fallback while disconnected;
   - RTT and simulation-time display.
5. `deploy/`:
   - builder and runtime Docker images on `nvidia/cuda:12.8` for Ubuntu 24.04;
   - compose file;
   - TLS proxy;
   - a runbook for a Volta+ GPU VM (T4, L4 or A10G class) with a CUDA 12.8-capable driver.
6. Tests: a 30-minute soak, a reconnect test, killing the solver mid-session, poor-network simulation (`tc netem`), and malformed-input fuzzing.

**Exit gate:**

- A 30-minute live session runs without leaks: GPU memory stays flat.
- Stale poses are dropped, with no queue growth under a slow solver.
- Reconnect takes < 5 s.
- Invalid or unauthenticated input is rejected.
- The service runs with no Colab dependency.

### M7: Realistic compositing (5–8 days; starts after M3)

1. `tools/calibration`: OpenCV checkerboard calibration producing an intrinsics JSON. The R3F camera uses its FOV, principal point and aspect ratio.
2. Depth proxies for arms, hands, head, neck and torso interior. They are slightly inflated and drawn before the garment.
3. Masks:
   - The selfie person mask runs every frame.
   - The multiclass body-skin mask runs at a reduced rate (every 2–3 frames, at 256×256), with motion-compensated reuse.
   - The garment shader cuts out pixels where skin and the arm-proxy depth agree that the arm is in front.
4. Protection rules: never draw the garment over the face hull (from face landmarks) or over the hand proxies.
5. Edge feathering, plus a lighting approximation: ambient and key-light intensity and tint from the face and neck luminance.
6. Run the test matrix, including crossed arms.

**Exit gate:**

- On the crossed-arms clip, the arm is in front in ≥ 90% of sampled frames.
- No garment over the face or hands in sampled frames.
- Render stays ≥ 30 fps, or the gap is documented.

### M8: Optimization and acceptance (4–6 days)

1. Per-stage timing and an end-to-end latency test using a screen-flash method, as in the prototype.
2. Simulation mesh sweep at 1,000, 2,000 and 3,000 vertices: quality against cost.
3. Bandwidth: int16 quantization against the garment bounding box (12 → 6 bytes per vertex), measured.
4. Solver tuning: iterations, substeps, collision pair updates.
5. Evaluate residual mode, which renders skinning at the current pose plus the physics offset from the simulated pose, to hide latency.
6. Move MediaPipe into a worker only if profiling shows main-thread contention.
7. Benchmark report, known limitations, and the acceptance matrix (spec §18).

**Exit gate:** `docs/BENCHMARKS.md` gives the measured numbers against each target, and every acceptance criterion is marked pass or fail with evidence.

---

## 7. Blockers and missing inputs

| # | Blocker | Impact | Action |
|---|---|---|---|
| B1 | No wearable T-shirt asset. The coat fails validation; the hoodie has no texture or skin and is the wrong garment type | Blocks M2 and everything after it | Owner: provide front and back photos and a size chart for one T-shirt |
| B2 | No CLO 3D or Marvelous Designer license | M2 quality and speed | Owner: get a license or trial, or accept the slower Blender-only fallback |
| B3 | No NVIDIA GPU locally | All PhysX work is remote | Colab for M4. A GPU VM for M6 |
| B4 | Colab GPU availability is not guaranteed, and the driver may not support CUDA 12.8 | M4 may stall | The environment check stops early. Fallback: run M4 on the M6 GPU VM |
| B5 | Colab cannot host a live service | Live mode needs paid hosting | Owner: pick a GPU VM provider and budget before M6 |
| B6 | Surface self collision only works from PhysX 5.12.0 onward | Sleeve-torso contact quality | Pin 5.13.0 (`ovphysx-0.8.0`). Fallback 5.9.1 without self collision |
| B7 | PhysX docs site contradicts the CHANGELOG on deformable surfaces | API risk | Treat the pinned headers and snippets as ground truth (T4.5) |
| B8 | Blender, CMake and Clang are not installed locally | Step 0 | Install pinned versions |
| B9 | Camera: the prototype's phone bridge alone adds 116.7 ms | The 100 ms target is unreachable with that camera | Use a PC USB webcam and measure its latency in M1 |
| B10 | Asset licenses: the coat (Tripo) license is unknown; the hoodie needs CC-BY attribution | Distribution | Record licenses in `source.json`. Don't ship the coat |

## 8. Decisions needed from the owner

1. Which T-shirt (product photos and size chart) to use for `tshirt-01`.
2. CLO 3D, Marvelous Designer, or the Blender-only fallback.
3. GPU VM provider and region for M6. Pick the region closest to users to keep RTT under 50 ms.
4. Which camera to use: a PC USB webcam (recommended) or the phone bridge.
5. Whether a commercial launch is planned. That determines the SMPL path and a legal review of the PhysX GPU binary terms.

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| The PhysX deformable-surface API changes between releases | Pin the tag, wrap PhysX behind `GarmentSimulation`, and verify against the pinned headers |
| Cloth is unstable under fast pose changes or when tracking reacquires | Root-local simulation, a velocity clamp on proxies, substeps, and reset to the skinned pose on reacquire |
| End-to-end latency makes cloth lag behind the body | Apply the root transform client-side at the camera rate, use interpolation, and evaluate residual mode (M8) |
| Back-facing poses swap left and right landmarks | Continuity filter on torso yaw. Use face-landmark visibility as a back-facing cue. Document the failure cases |
| Depth is ambiguous from one RGB camera | Calibrated body dimensions, anthropometric priors, and honest limits in the docs |
| Browser GPU contention between MediaPipe and three.js on integrated graphics | Measure per stage, reduced-rate multiclass masks, and a cap on render resolution |
| Bandwidth at 30 Hz × 2,000 vertices × 12 B ≈ 5.8 Mbit/s | int16 quantization (about 2.9 Mbit/s) and a lower simulation vertex count if needed |

## 10. Known limitations, expected up front

- The single RGB camera gives no true body measurements or hidden geometry. The body is an approximation from capsules and convex shapes.
- The user's real clothing stays visible around the virtual garment. Masking the multiclass "clothes" class or replacing appearance is a later enhancement.
- Rotational inertial effects are not simulated in the root-local frame. Linear inertia is optional and approximate.
- One concurrent session at first. Colab output is offline replay only.

## 11. Deliverables mapping (spec §19)

| Deliverable | Milestone |
|---|---|
| 1 Frontend source | M1, M3, M5, M6, M7 |
| 2 Native C++ PhysX solver | M4, M6 |
| 3 Colab notebook | M4 |
| 4 Validated wearable garment | M2 |
| 5 Body collision model | M3 |
| 6 Asset validation tools | M2 |
| 7 Recorded simulation replay | M4B, M5 |
| 8 WebSocket protocol spec | M6 |
| 9 Deployable GPU service configuration | M6 |
| 10 Setup documentation (`PHYSX_SETUP`, `COLAB_SETUP`, `ASSET_PIPELINE`, `DEPLOYMENT`) | M2, M4, M6 |
| 11 Benchmark results | M4B, M8 |
| 12 Known limitations and future work | M8 |
