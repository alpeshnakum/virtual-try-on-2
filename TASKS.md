# Tasks

The full plan is in [`IMPLEMENTATION_PLAN.md`](IMPLEMENTATION_PLAN.md) and the design in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

**Status:** `[ ]` todo · `[~]` in progress · `[x]` done · `[!]` blocked. Work proceeds top-down within each milestone. A milestone's **Gate** must pass before any dependent milestone starts.

## Planning (2026-11-25)

- [x] P.1 Inspect the repository. It is empty and not under git.
- [x] P.2 Inspect the prototype `../virtual-try-on-platform`. Reusable modules are identified in plan §2.2.
- [x] P.3 Inspect the existing GLBs. The coat fails; the hoodie is only a partial pass (plan §2.3).
- [x] P.4 Verify PhysX version, deformable surface API, build requirements and license, plus the Colab, MediaPipe and SMPL facts (plan §3).
- [x] P.5 Write `IMPLEMENTATION_PLAN.md`, `docs/ARCHITECTURE.md` and `TASKS.md`.
- [ ] P.6 Owner decisions D1–D5 (plan §8): T-shirt, CLO/MD, GPU VM, camera, commercial intent.

## Step 0: Repository and tooling

- [ ] T0.1 Set up `git init`, `.gitignore` and Git LFS for `*.glb`, `*.bin`, `*.blend` and `*.zip`.
- [ ] T0.2 Create the folder structure (ARCHITECTURE §14).
- [ ] T0.3 Scaffold `frontend/` with Next.js (TS, App Router). Add three, R3F, Drei, `@mediapipe/tasks-vision`, zustand, vitest and Playwright, with exact versions pinned.
- [ ] T0.4 Add a postinstall step that self-hosts the MediaPipe WASM and models (pinned URLs) in `public/models/mediapipe/`.
- [ ] T0.5 Install a pinned Blender release and set up the `tools/` Python venv (trimesh, numpy, pymeshlab, rembg, pytest, opencv-python).
- [ ] T0.6 Copy the existing GLBs to `assets/garment-models/_incoming/`, each with a `source.json` holding its license.
- [ ] **Gate 0:** `pnpm dev` serves `/try-on`, `pnpm test` passes, and `blender -b --version` works.

## M1: Webcam and tracking

- [ ] T1.1 `useWebcam`: start and stop, device list, 720p30, and error messages for denied, missing, busy and over-constrained cameras.
- [ ] T1.2 `WebcamView`: video plus aligned overlay canvas and a CSS-mirrored container. The HUD sits outside the mirror.
- [ ] T1.3 `lib/pose/frameLoop.ts`: rVFC loop with monotonic timestamps.
- [ ] T1.4 Port `tracker.ts`: PoseLandmarker in VIDEO mode, GPU delegate, full model with lite fallback.
- [ ] T1.5 Port `one-euro.ts` and `body-state.ts`. Add per-landmark confidence filtering (visibility and presence, hold and decay).
- [ ] T1.6 `lib/pose/coords.ts`: frame conversions and the mirroring rule, with unit tests.
- [ ] T1.7 Torso yaw, pitch and roll, plus the continuity filter against left/right swaps.
- [ ] T1.8 Arm orientation: upper-arm and forearm directions in the chest frame.
- [ ] T1.9 Root translation solve with default intrinsics and a configurable HFOV, with unit tests on synthetic projections.
- [ ] T1.10 Running estimate of body proportions.
- [ ] T1.11 Debug view showing landmarks, skeleton, torso axes, FPS and pose time.
- [ ] T1.12 Pose recorder exporting the `pose-sequence.v1` manifest and binary.
- [ ] T1.13 Record the test set: front, 45°, 90°, back, raised arms, crossed arms, rapid movement.
- [ ] T1.14 Measure the PC webcam's latency (flash test).
- [ ] **Gate 1:**
  - Pose runs at ≥ 20 fps at 720p.
  - Still jitter is ≤ 1.5 px/frame.
  - Torso yaw is within ±15° on the 0°, 45° and 90° clips.
  - Tracking loss and recovery each take < 500 ms.
  - The camera error messages are verified.
  - All 7 clips are saved.

## M2: Garment asset pipeline and validation

- [ ] T2.1 Write `docs/ASSET_PIPELINE.md` and `garment.schema.json`.
- [ ] T2.2 Build the canonical mannequin and 13-bone rig in A-pose. Export `assets/body/mannequin.glb` and `body-rig.json`.
- [ ] T2.3 Write `validate_garment.py`, covering checks G1–G10 and S1–S6, with pytest fixtures.
- [ ] T2.4 Write the baseline validation report for the three existing GLBs and commit it to `docs/`.
- [!] T2.5 Get the T-shirt inputs: front and back photos, size chart, fabric type and license. Blocked on owner decision D1.
- [!] T2.6 Pattern, sew and drape in CLO 3D or MD on the mannequin. Export a single-layer, triangulated mesh with UVs. Blocked on owner decision D2; the fallback is a Blender shell.
- [ ] T2.7 Cut out the photos with rembg, project them onto the UV panels, and bake a 2K sRGB texture plus colour variants.
- [ ] T2.8 Blender scripts: clean, normals, scale and orientation, weight transfer, render GLB export.
- [ ] T2.9 `mesh_processing`: remesh the simulation mesh to 1,000–3,000 vertices with boundaries kept.
- [ ] T2.10 Generate the embedding (`embedding.bin`) and check its rest reconstruction error.
- [ ] T2.11 Classify the openings, pick the attachment vertex sets, and write `garment.json` with `simMeshHash`.
- [ ] T2.12 `/viewer` page: render and simulation wireframes, loops, normals, UV checker, weight heatmap, embedding error, front, side and back views.
- [ ] T2.13 Colour check of the texture against the product photo, as ΔE2000 over sampled patches.
- [ ] **Gate 2:** the validator passes on `tshirt-01`, the viewer review passes, and median ΔE2000 is < 5.

## M3: Body fitting and skinned garment

- [ ] T3.1 Runtime body rig matching `body-rig.json`.
- [ ] T3.2 Calibration overlay and logic: 3 s A-pose, medians, optional height. Produces `BodyDims`.
- [ ] T3.3 Swing-twist joint rotations, joint limits, and a confidence fallback.
- [ ] T3.4 `body-proxy.json`, with shapes and ratios per bone. Shared with the solver.
- [ ] T3.5 Proxy rendering: wireframe in debug mode, depth-only otherwise.
- [ ] T3.6 Skinned garment bound by bone names, plus size scaling.
- [ ] T3.7 `GarmentSelector`: catalogue, thumbnails, size, colour and reset.
- [ ] T3.8 Pose replay player for the recorded clips.
- [ ] T3.9 Unit test that proves no transform is applied twice.
- [ ] **Gate 3:**
  - On the clips, the garment follows the torso at 0°, 45°, 90° and from the back, and the sleeves follow the arms.
  - The proxies align with the arms.
  - Calibration takes < 10 s, and repeats within ±5% over 3 runs.

## M4A: PhysX build and API validation (runs in parallel with M1–M3)

- [ ] T4.1 Notebook skeleton `notebooks/physx_cloth_simulation.ipynb` with the 9 sections, idempotent cells and a Drive mount.
- [ ] T4.2 Section 1, environment check. Stop if any of these fail:
  - GPU compute capability ≥ 7.0;
  - driver CUDA ≥ 12.8;
  - CMake ≥ 3.21;
  - glibc ≥ 2.31.
- [ ] T4.3 Section 2, dependencies: install clang, CMake and the CUDA 12.8 toolkit if missing. Clone PhysX at tag `ovphysx-0.8.0` and confirm the top of `physx/CHANGELOG.md` is v5.13.0. Record the SHA.
- [ ] T4.4 Section 3, build: list the presets, choose the Clang GPU preset, turn on snippets and reduced architectures, build release and checked, and cache the tarball on Drive.
- [ ] T4.5 Run the official deformable-surface snippet. Close the plan §3.5 checks against the headers, then write `docs/PHYSX_SETUP.md`.
- [ ] T4.6 `physics-engine` CMake project linked to the pinned build, with GoogleTest.
- [ ] T4.7 Initialize the foundation, physics, CUDA context manager and GPU scene, then assert the GPU path.
- [ ] T4.8 Section 4: drop a 32×32 cloth under gravity onto a static sphere, then onto a moving kinematic capsule. Export the frames.
- [ ] **Gate 4A:**
  - The build succeeds at the pinned SHA, and the snippet runs.
  - The cloth comes to rest on the sphere and the capsule, with penetration ≤ thickness + 1 mm.
  - The GPU path is confirmed.

## M4B: Garment simulation (needs Gates 2 and 3)

- [ ] T4.9 Native garment loader and validation: bounds, degenerate triangles, hash.
- [ ] T4.10 `BodyCollider`: kinematic proxies from `body-proxy.json` with substep target interpolation.
- [ ] T4.11 `GarmentSimulation`: material, surface, neck and shoulder attachments, root-local gravity.
- [ ] T4.12 Start-up ramp, reset, explosion detection.
- [ ] T4.13 `vto_sim_replay` CLI: pose sequence in, `frames.bin` and `timings.json` out.
- [ ] T4.14 Sections 5–6: load the garment and simulate all 7 clips.
- [ ] T4.15 Section 7: preview MP4s, rest-versus-deformed comparison, penetration statistics.
- [ ] T4.16 Parameter sweep, then write the chosen defaults into `garment.json`.
- [ ] T4.17 Section 8, benchmark: step time (mean and p95), FPS, GPU utilization and memory, vertex count, penetration, bytes per frame.
- [ ] T4.18 Section 9: export the zip to Drive and copy the replay files to `frontend/public/replay/`. Write `docs/COLAB_SETUP.md`.
- [ ] **Gate 4B:**
  - All 7 clips run with no NaN or explosion.
  - Median penetration is ≤ collision thickness.
  - Step time is ≤ 33 ms on a T4, or the gap is documented.
  - Reproducibility RMS is ≤ 1 mm, or the nondeterminism is documented.

## M5: Frontend replay integration

- [ ] T5.1 Shared `frames.bin` and FRAME decoder, with golden tests.
- [ ] T5.2 `PhysicsProvider` interface and `ReplayProvider`.
- [ ] T5.3 Replay player that syncs poses and simulation frames, with an optional local background video.
- [ ] T5.4 Embedding deformation done in place: positions, normals, bounding sphere, root transform.
- [ ] T5.5 Interpolation (jitter) buffer with adaptive delay.
- [ ] T5.6 Debug toggles: simulation and render wireframes, embedding error, physics timing.
- [ ] **Gate 5:**
  - All 7 clips replay at ≥ 30 fps.
  - Texture and UVs are intact, with no popping.
  - In physics mode the garment is not a `SkinnedMesh`.

## M6: Live GPU service

- [ ] T6.1 `docs/API_PROTOCOL.md`, plus TS, C++ and Python codecs that share golden vectors.
- [ ] T6.2 `vto_sim_server`: Unix-domain-socket framing, session table, latest-wins slot, step loop, cleanup.
- [ ] T6.3 FastAPI gateway:
  - `/healthz`, `POST /v1/sessions` and `/ws/sim`;
  - JWT auth and origin check;
  - validation and rate limits;
  - session manager with timeouts and heartbeat;
  - solver supervisor;
  - metrics.
- [ ] T6.4 Next.js route `app/api/physics-token` that mints short-lived tokens. The key stays server-side.
- [ ] T6.5 `LiveProvider` and `usePhysicsConnection`:
  - transport worker;
  - reconnect with backoff and resume;
  - in-flight limit and timeouts;
  - skinned fallback;
  - RTT display.
- [ ] T6.6 `deploy/`: Dockerfiles on `nvidia/cuda:12.8` for Ubuntu 24.04, compose file, Caddy TLS, `docs/DEPLOYMENT.md`.
- [!] T6.7 Provision a GPU VM (Volta+, CUDA 12.8 driver) and deploy. Blocked on owner decision D3.
- [ ] T6.8 Soak and failure tests: 30-minute session, reconnect, solver kill, `tc netem`, input fuzzing.
- [ ] **Gate 6:**
  - The 30-minute session shows no leak.
  - Stale poses are dropped.
  - Reconnect takes < 5 s.
  - Invalid input is rejected.
  - The service has no Colab dependency.

## M7: Realistic compositing (starts after Gate 3)

- [ ] T7.1 `tools/calibration`: OpenCV checkerboard capture producing the intrinsics JSON. Apply it to the R3F camera (FOV, view offset).
- [ ] T7.2 Depth-only proxies for head, neck, arms, hands and torso interior, with configurable inflation.
- [ ] T7.3 Selfie person mask every frame. Multiclass body-skin mask at a reduced rate, reused with motion compensation.
- [ ] T7.4 Garment shader: arm-in-front cut, face-hull and hand protection, edge feathering.
- [ ] T7.5 Lighting approximation from face and neck luminance. Neutral tone mapping.
- [ ] T7.6 Write `docs/LIMITATIONS.md`, covering visible real clothing and clothes-region masking as future work.
- [ ] **Gate 7:**
  - On the crossed-arms clip, the arm is in front in ≥ 90% of sampled frames.
  - The garment never covers the face or hands.
  - Render stays ≥ 30 fps, or the gap is documented.

## M8: Optimization and acceptance

- [ ] T8.1 Per-stage timing and an end-to-end latency measurement.
- [ ] T8.2 Simulation mesh sweep at 1,000, 2,000 and 3,000 vertices: quality against cost.
- [ ] T8.3 int16 vertex quantization, with bandwidth measured.
- [ ] T8.4 Solver tuning: iterations, substeps, pair updates, inertia factor.
- [ ] T8.5 Evaluate residual mode, which renders skinning at the current pose plus the physics offset.
- [ ] T8.6 Move MediaPipe to a worker, only if profiling justifies it.
- [ ] T8.7 Write `docs/BENCHMARKS.md` with measured values against each target.
- [ ] T8.8 Acceptance matrix (spec §18) over front, 45°, 90°, back, raised arms, crossed arms and rapid movement, with evidence for each item.
- [ ] **Gate 8:** every acceptance criterion is marked pass or fail with evidence, and the limitations are documented.
