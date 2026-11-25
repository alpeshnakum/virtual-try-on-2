# Architecture

This document is the technical design behind [`IMPLEMENTATION_PLAN.md`](../IMPLEMENTATION_PLAN.md).

**PhysX names:** the plan's §3.1 lists the names verified against official documentation. Any name marked *(verify)* must be confirmed against the headers of the pinned PhysX commit before code depends on it.

**Interface names:** names such as `vto_create_session` belong to this application. They are not PhysX functions.

## 1. Deployment view

```mermaid
flowchart LR
  subgraph Device["User PC (browser)"]
    CAM[Webcam] --> CAP[Capture]
    CAP --> POSE[Pose + masks]
    POSE --> FIT[Body fitting]
    FIT --> PROV{Physics provider}
    PROV --> REND[Garment render + composite]
    CAP --> REND
  end
  subgraph Workstation["Asset workstation"]
    IMG[Product JPGs + size chart] --> CLO[CLO 3D / MD]
    CLO --> BL[Blender scripts]
    BL --> MP[mesh_processing]
    MP --> VAL[asset_validation]
  end
  subgraph Colab["Google Colab (batch only)"]
    NB[Notebook] --> REPLAY[vto_sim_replay]
  end
  subgraph GPUVM["GPU VM (live mode)"]
    GW[FastAPI gateway] <-->|UDS frames| SRV[vto_sim_server<br/>PhysX + CUDA]
  end
  VAL -->|GLB, sim.bin, embedding.bin, garment.json| Device
  VAL --> Colab
  VAL --> GPUVM
  FIT -.->|recorded pose sequences| Colab
  REPLAY -.->|frames.bin| PROV
  PROV <-->|wss: POSE / FRAME| GW
```

Raw video never leaves the device. Only pose sequences, body dimensions, garment IDs and session parameters cross the network. That holds for both Colab uploads and the live WebSocket.

## 2. Modules

| # | Module | Responsibility | Location | Main output |
|---|---|---|---|---|
| 1 | Webcam capture | Device selection, start and stop, errors, frame timestamps, display mirroring | `frontend/hooks/useWebcam.ts`, `components/WebcamView.tsx`, `lib/pose/frameLoop.ts` | `HTMLVideoElement`, `{frame, mediaTimeMs}` |
| 2 | Pose estimation | MediaPipe Pose Landmarker (VIDEO), confidence filtering, One Euro smoothing, tracking state, masks | `frontend/lib/pose/`, `hooks/usePoseTracking.ts` | `PoseSample` (33 image and world landmarks, visibility, state) |
| 3 | Body fitting | Calibration, `BodyDims`, root solve, joint rotations, proxy transforms | `frontend/lib/body/`, `hooks/useBodyFitting.ts` | `BodyPose`, `BodyDims`, proxy transforms |
| 4 | Garment assets | Catalogue, loading, metadata, embedding, size and colour variants, validation tooling | `frontend/lib/garments/`, `tools/`, `assets/` | `GarmentRuntime` (render geometry, sim topology, embedding) |
| 5 | PhysX simulation | Native solver, sessions, replay CLI, server process; gateway | `physics-engine/`, `backend/` | Root-local simulation vertex frames |
| 6 | Rendering and compositing | R3F scene, camera matched to intrinsics, depth proxies, masks, interpolation, lighting | `frontend/components/TryOnScene.tsx`, `GarmentRenderer.tsx`, `BodyOcclusion.tsx`, `lib/rendering/` | Composited canvas over the video |

The modules communicate only through the types in §5, §6, §8 and §9. Each can be tested on its own with recorded inputs.

## 3. Coordinate systems and units

| Frame | Axes | Units | Origin | Used by |
|---|---|---|---|---|
| MediaPipe image | x right, y down (unmirrored image) | normalized [0, 1] | top-left | Pose output |
| MediaPipe world | x right, y down, z away from camera | metres | hip midpoint | Pose output |
| Camera (OpenCV) | x right, y down, z forward | metres | camera centre | Root translation solve |
| **App world** | x right, **y up**, **z toward viewer** (camera looks along −Z) | metres | camera centre | Three.js scene, body rig, proxies |
| **Root-local** | the pelvis bone frame inside app world | metres | pelvis joint | PhysX scene, simulation vertices, `sim.bin` rest pose |

Rules:

- **Conversions.**
  - MediaPipe world and OpenCV camera axes to app world: `(x, y, z) → (x, −y, −z)`.
  - Root-local to app world: `p_world = T_root · p_local`, applied in the browser at render time.
- **Mirroring is display-only.** All computation stays in unmirrored camera space. A single CSS `transform: scaleX(-1)` on the container holding both the `<video>` and the WebGL canvas mirrors them together. Text and HUD live outside that container. MediaPipe "left" always means the subject's left.
- **Root translation solve.** For visible landmarks `i` with world positions `X_i` (OpenCV axes, hip-centred) and pixel positions `(u_i, v_i)`, solve for the translation `t` by visibility-weighted linear least squares on:

  ```
  fx·tx − (u_i − cx)·tz = (u_i − cx)·Z_i − fx·X_i
  fy·ty − (v_i − cy)·tz = (v_i − cy)·Z_i − fy·Y_i
  ```

  Then smooth `t` with a One Euro filter. Intrinsics `(fx, fy, cx, cy)` come from `tools/calibration` (M7). Until then they come from a configurable default HFOV.
- **Torso frame.**
  - `across = normalize(L_shoulder − R_shoulder)`
  - `up = normalize(mid_shoulder − mid_hip)`, then orthogonalized against `across`
  - `forward = across × up`
  - Yaw, pitch and roll come from this basis. The pelvis uses the hips in place of the shoulders.
  - A continuity filter rejects 180° flips caused by left/right swaps when the user faces away.

## 4. Runtime flows

### 4.1 Live mode

```mermaid
sequenceDiagram
  participant V as Video (rVFC)
  participant P as Pose + fit (main)
  participant W as Transport worker
  participant G as Gateway
  participant S as vto_sim_server
  participant R as Renderer (useFrame)
  V->>P: frame, mediaTimeMs
  P->>P: detectForVideo → filter → BodyPose
  P->>R: root pose + rig (local, every frame)
  P->>W: BodyPose (only if inFlight < 2, else keep newest pending)
  W->>G: POSE (binary)
  G->>S: latest-wins slot (older pose overwritten)
  S->>S: kinematic targets → simulate×N → readback
  S->>G: FRAME (seq, timings, Float32 xyz)
  G->>W: FRAME
  W->>R: transfer ArrayBuffer → jitter buffer
  R->>R: interpolate → embed → normals → T_root → draw
```

### 4.2 Replay mode

`ReplayProvider` loads `public/replay/<clip>/manifest.json`, `poses.bin` and `frames.bin`.

- The recorded poses drive the rig and the root transform, which keeps them in sync with the simulation.
- The simulation frames come from Colab output.
- Optionally, a locally recorded `.webm` of the same clip plays as the background so compositing can be checked. The video is never uploaded.

### 4.3 Degraded modes

| Condition | Behaviour |
|---|---|
| Physics unavailable or disconnected | The garment is rendered skinned on the rig (M3 path), with a "physics offline" badge |
| Tracking partial | Low-confidence joints hold their last value and decay to rest. The garment stays |
| Tracking lost for more than 500 ms | Fade the garment out and pause physics. On reacquire, reset the simulation to the skinned pose and fade back in |
| Simulation explodes (NaN or speed limit) | The server resets the session and flags the status. The client shows skinned output until the next valid frame |

## 5. Body model

### 5.1 Rig (`assets/metadata/body-rig.json`)

There are 13 bones, all named consistently across the rig file, the garment GLB skins, the proxies and the protocol joint order:

```
0 pelvis (root) · 1 spine · 2 chest · 3 neck · 4 head
5 clavicle_l · 6 upperarm_l · 7 forearm_l · 8 hand_l
9 clavicle_r · 10 upperarm_r · 11 forearm_r · 12 hand_r
```

- **Rest pose:** `a-pose-v1`, arms about 45° below horizontal. The same pose is used for the canonical mannequin, the CLO/MD drape, the `sim.bin` rest positions and the solver.
- **Joint rotations:** a swing-twist decomposition per bone.
  - Swing comes from the rest direction to the measured direction (for example, shoulder to elbow in the chest frame).
  - Twist comes from the elbow plane, or from the hand landmarks for the forearm.
  - Rotations are clamped by joint limits.
  - Low-confidence joints hold, then decay toward the rest pose.

### 5.2 Collision proxies (`assets/metadata/body-proxy.json`)

One file defines every proxy. The browser uses it for debug rendering and depth occlusion; the solver uses it for kinematic colliders.

| Proxy | Bone | Shape | Physics | Depth occluder |
|---|---|---|---|---|
| chest | chest | capsule across L–R (convex hull optional) | yes | yes (interior) |
| abdomen | spine | capsule across L–R | yes | yes (interior) |
| hips | pelvis | capsule across L–R | yes | yes (interior) |
| shoulder_l/r | clavicle | sphere | yes | yes |
| upperarm_l/r | upperarm | capsule along bone | yes | yes |
| forearm_l/r | forearm | capsule along bone | yes | yes |
| hand_l/r | hand | capsule | optional | yes |
| neck | neck | capsule | yes (collar) | yes |
| head | head | ellipsoid (sphere for physics) | no | yes |

- **Sizes:** dimensions are ratios applied to `BodyDims` (shoulder width, torso length, segment lengths). The ratios live in the file and are tuned in M3.
- **Chest and abdomen depth:** these are assumptions, because a single RGB camera cannot observe them.
- **Occluder inflation:** occluders are inflated slightly, by a configurable amount, to hide edge cracks.

### 5.3 Calibration and `BodyDims`

`BodyDims` holds: shoulder width, hip width, torso length, upper-arm and forearm lengths (left and right), neck length, the optional user height, and the scale source (`mediapipe` or `height`).

These values are medians over the 3-second A-pose capture. They are recomputed only when the user recalibrates.

## 6. Garment data model

### 6.1 Files

```
assets/
  source-images/tshirt-01/{front.jpg, back.jpg, side.jpg, size-chart.json, source.json}
  garment-models/tshirt-01/{source/…, tshirt-01.glb}
  simulation-meshes/tshirt-01/{sim.bin, embedding.bin}
  metadata/{tshirt-01.garment.json, body-rig.json, body-proxy.json, schema/garment.schema.json}
  body/mannequin.glb
frontend/public/models/garments/{index.json, tshirt-01/…}   ← published copy
```

The **render GLB** is the high-resolution mesh. It is skinned to `body-rig.json` bones, has UVs, and embeds its baseColor texture (sRGB) plus an optional normal map. Colour variants are separate textures per product colour, taken from that colour's photos. They are never a tint, because tinting would change the design.

### 6.2 Binary formats (little-endian)

`sim.bin`:

```
u32 magic 'VTOS' · u32 version=1 · u32 vertexCount · u32 triangleCount · u32[4] reserved
f32[3·vertexCount]  rest positions, root-local metres, a-pose-v1, size M
u32[3·triangleCount] triangle indices (CCW, outward normals)
```

`embedding.bin`, with one 16-byte record per render vertex in GLB vertex order:

```
u32 magic 'VTOE' · u32 version=1 · u32 renderVertexCount · u32 simTriangleCount
{ u32 simTriangle · f32 b1 · f32 b2 · f32 normalOffset } × renderVertexCount
p_render = (1−b1−b2)·x_a + b1·x_b + b2·x_c + normalOffset·n̂(x_a,x_b,x_c)
```

`n̂` is the barycentric interpolation of the simulation vertex normals, which are recomputed every frame (a cheap step at about 2,000 vertices).

### 6.3 `garment.json`

Values shown as `null` are filled in by the M4 parameter sweep. Nothing here is guessed in advance.

```jsonc
{
  "id": "tshirt-01", "version": 1, "type": "tshirt", "units": "m", "restPose": "a-pose-v1",
  "render": { "glb": "tshirt-01.glb", "vertexCount": 0 },
  "sim": { "mesh": "sim.bin", "embedding": "embedding.bin", "vertexCount": 0, "triangleCount": 0,
           "simMeshHash": "sha256:…" },
  "sizes": { "S": { "scale": [1, 1, 1] }, "M": { "scale": [1, 1, 1] }, "L": { "scale": [1, 1, 1] } },
  "colors": [{ "id": "white", "texture": "tshirt-01-white.ktx2", "thumbnail": "white.jpg" }],
  "material": { "youngsModulus": null, "poissons": null, "thickness": null, "bendingStiffness": null,
                "bendingDamping": null, "elasticityDamping": null, "dynamicFriction": null, "density": null },
  "solver": { "dt": null, "positionIterations": null, "velocityIterations": null, "collisionSubsteps": null,
              "collisionPairUpdates": null, "selfCollision": true, "selfCollisionFilterDistance": null,
              "collisionThickness": null, "linearDamping": null, "maxLinearVelocity": null },
  "attachments": [ { "kind": "neck", "bone": "chest", "vertices": [] },
                   { "kind": "shoulderSeam", "bone": "chest", "vertices": [] } ],
  "openings": { "neck": [], "hem": [], "sleeve_l": [], "sleeve_r": [] },
  "source": { "images": "…", "license": "…", "attribution": "…" }
}
```

Sizes are per-axis scales applied to the rest mesh at session creation. Topology and the hash never change within a garment version, so the client and server always agree on vertex order.

### 6.4 Validation checks (`tools/asset_validation/validate_garment.py`)

The validator writes a JSON and Markdown report and exits non-zero on any failure.

| ID | Check | Pass criterion |
|---|---|---|
| G1 | Triangles only, garment primitives identified | no quads or n-gons |
| G2 | Units and dimensions | metres; bounding-box and measured widths within ±3% of the size chart |
| G3 | Manifold | 0 edges with more than 2 faces; 0 non-manifold vertices |
| G4 | Openings | exactly 4 major boundary loops classified as neck, hem, sleeve_l and sleeve_r by position |
| G5 | Wearable single-layer shell | rays from the mannequin's torso and arm axes hit the garment once within the expected radius band; the mannequin is inside |
| G6 | Normals | ≥ 99% of faces outward-facing by ray test; consistent winding |
| G7 | UVs | `TEXCOORD_0` present, in [0, 1], no zero-area UV triangles; island overlap reported |
| G8 | Texture | baseColor present, sRGB, ≥ 1024²; normal map optional |
| G9 | Skin | `JOINTS_0` and `WEIGHTS_0` present; weights sum to 1 ± 1e-3; joint names are a subset of `body-rig.json` |
| G10 | Mesh hygiene | no degenerate or duplicate faces; no self-intersections |
| S1 | Simulation mesh size | 1,000–3,000 vertices; one component; loops match G4 |
| S2 | Triangle quality | ≥ 95% of triangles with minimum angle ≥ 20°; max/min edge-length ratio ≤ 4 |
| S3 | Rest clearance | distance to proxies at canonical dimensions ≥ `collisionThickness` |
| S4 | Embedding | every render vertex mapped; \|offset\| ≤ 5 mm; rest reconstruction RMS ≤ 1 mm |
| S5 | Attachments | neck and shoulder sets are non-empty and lie in the expected region |
| S6 | Hash | `simMeshHash` matches `sim.bin` |

## 7. Physics engine (`physics-engine/`)

### 7.1 Components

| Class | Owns |
|---|---|
| `PhysicsEngine` | `PxFoundation`, `PxPhysics`, `PxCudaContextManager` (from `PxCreateCudaContextManager`), CPU dispatcher, garment library (loaded meshes and cooked data, cached by `simMeshHash`) |
| `SimulationSession` | Its own GPU `PxScene` (`PxSceneFlag::eENABLE_GPU_DYNAMICS`, `PxBroadPhaseType::eGPU`, `sceneDesc.cudaContextManager`), a `BodyCollider`, a `GarmentSimulation`, the simulation clock, the latest-pose slot and statistics |
| `BodyCollider` | One kinematic `PxRigidDynamic` (`PxRigidBodyFlag::eKINEMATIC`) per proxy, with sphere and capsule shapes (convex optional). Computes targets from `BodyPose` and `BodyDims` and interpolates them per substep through `setKinematicTarget` |
| `GarmentSimulation` | `PxDeformableSurfaceMaterial`; a triangle-mesh shape created with that material; the `PxDeformableSurface` actor, created *(verify)* and attached with `attachShape`; `PxDeformableAttachment` sets from neck and shoulder vertices to the chest kinematic actor; buffer I/O |
| `server/SolverServer` | Unix-domain-socket listener, frame codec, session table, watchdog |
| `tools/vto_sim_replay` | CLI: garment + pose sequence → `frames.bin` + `timings.json` |

### 7.2 Solver interface (C ABI, `include/vto/solver.h`)

```c
typedef struct VtoEngine VtoEngine;
typedef uint32_t VtoGarment;
typedef uint32_t VtoSession;

int  vto_initialize(const VtoEngineConfig* cfg, VtoEngine** out);
int  vto_load_garment(VtoEngine* e, const char* garmentDir, VtoGarment* out);
int  vto_create_session(VtoEngine* e, VtoGarment g, const VtoSessionConfig* cfg,
                        const VtoBodyDims* dims, VtoSession* out);
int  vto_update_body_pose(VtoEngine* e, VtoSession s, const VtoBodyPose* pose);
int  vto_simulate_step(VtoEngine* e, VtoSession s, double targetTimeMs, VtoStepStats* stats);
int  vto_get_garment_vertices(VtoEngine* e, VtoSession s, float* xyz, uint32_t capacity, uint32_t* count);
int  vto_reset_simulation(VtoEngine* e, VtoSession s);
int  vto_destroy_session(VtoEngine* e, VtoSession s);
void vto_shutdown(VtoEngine* e);
```

Every function returns `0` or a `VTO_E_*` code. The ABI has no exceptions. The gateway never links it: it talks to `vto_sim_server` over a socket, so a CUDA fault cannot take the gateway down.

### 7.3 Step algorithm

```
on vto_update_body_pose: latest = pose            // overwrite; older poses are never queued
on vto_simulate_step(T):
  steps = 0
  while simTime + dt ≤ T and steps < maxCatchUp:
     α = (simTime + dt − prev.t) / (latest.t − prev.t)
     for proxy: setKinematicTarget(lerp/slerp(prev, latest, α))   // root-local
     scene.setGravity(R_root⁻¹ · (g − k·a_root))                 // k = inertia factor, 0 for MVP
     scene.simulate(dt); scene.fetchResults(true)
     simTime += dt; steps++
  if simTime + dt ≤ T: simTime = T, stats.dropped++               // too far behind: jump, don't spiral
  copy getPositionInvMassBufferD() → pinned host buffer (D→H copy, verify name) → pack xyz
  if any NaN or speed > limit: reset; stats.status |= EXPLODED
```

- **Root-local simulation.** Body proxies and the garment live in the pelvis frame, and the browser applies the pelvis transform at render time. Large world-space velocities never reach the solver, which helps stability. Gross motion also follows the body at the camera rate with no network delay. The cost is that rotational inertia is not simulated, and linear inertia only enters through `k`.
- **Start-up.**
  - Spawn the surface at the rest positions, scaled for the chosen size.
  - Spawn the proxies at the rest pose, shrunk to 90% of their size.
  - Over 0.5 s, grow them to the calibrated dimensions and blend from the rest pose to the tracked pose.
  - Settling damping is active during this ramp.
- **Reset.**
  - Write the rest positions and zero velocities to the device buffers.
  - Call `markDirty(PxDeformableSurfaceDataFlag::ePOSITION_INVMASS | eVELOCITY)` between `fetchResults` and the next `simulate`.
  - Run the start-up ramp again.
- **Self collision.** Controlled by `PxDeformableBodyFlag::eDISABLE_SELF_COLLISION` and `setSelfCollisionFilterDistance`. It needs SDK ≥ 5.12.0. On the 5.9.1 fallback it is turned off and documented.
- **Documented limits to evaluate in M4:**
  - which rigid geometry types collide with surfaces;
  - attachment behaviour against kinematic actors;
  - determinism;
  - the effect of `PxSceneFlag::eENABLE_DIRECT_GPU_API`, which disables surface sleep methods (CHANGELOG 5.7.0).

## 8. Physics provider abstraction (frontend)

```ts
export type PhysicsStatus = "idle" | "connecting" | "ready" | "degraded" | "error";

export interface SimFrame {
  seq: number;
  timestampMs: number;
  positions: Float32Array;
  queueMs: number;
  simMs: number;
  readbackMs: number;
  status: number;
}

export interface PhysicsProvider {
  readonly kind: "replay" | "live";
  readonly status: PhysicsStatus;
  start(init: SessionInit): Promise<SessionReady>;
  pushPose(pose: BodyPose): void;
  sample(renderTimeMs: number, out: Float32Array): boolean;
  reset(): void;
  stop(): void;
}
```

`ReplayProvider` (M5) and `LiveProvider` (M6) both implement this interface. The renderer only ever calls `sample()`. A `false` return means there is no frame, so the renderer uses skinned fallback.

## 9. Transport protocol (summary; full spec in `docs/API_PROTOCOL.md`, M6)

### 9.1 Control messages (JSON text frames)

| Message | Direction | Fields |
|---|---|---|
| `session.init` | Client → server | `protocol`, `sessionId?` (resume), `garmentId`, `garmentVersion`, `simMeshHash`, `size`, `bodyDims`, `clientCaps` |
| `session.ready` | Server → client | `sessionId`, `vertexCount`, `simMeshHash`, `simRateHz`, `maxInFlight` |
| `session.reset`, `session.close` | Client → server | none |
| `ping`, `pong` | Both | `t` |
| `error` | Server → client | `code` (`AUTH_FAILED`, `INVALID_MESSAGE`, `UNKNOWN_GARMENT`, `MESH_HASH_MISMATCH`, `SOLVER_UNAVAILABLE`, `SESSION_TIMEOUT`, `CAPACITY`, `INTERNAL`), `message`, `fatal`, `seq?` |

### 9.2 Binary frames (little-endian)

Common 40-byte header:

```
0  u32 magic 'VTO1'   4 u8 version   5 u8 type (1 POSE, 2 FRAME)   6 u16 flags
8  u8[16] sessionId   24 u32 seq      28 u32 payloadBytes            32 f64 timestampMs
```

The POSE payload is 296 bytes, so a full POSE message is 336 bytes:

```
0 u8 trackingState · 1 u8 jointCount(13) · 2 u16 reserved · 4 f32 confidence
8 f32[3] rootPosition (app world, m) · 20 f32[4] rootRotation (xyzw)
36 { f32[4] localRotation · f32 confidence } × 13
```

The FRAME payload is `24 + 12·V` bytes:

```
0 u32 vertexCount · 4 f32 queueMs · 8 f32 simMs · 12 f32 readbackMs · 16 u32 simStep · 20 u32 status
24 f32[3·V] positions (root-local, m)     ← offset 64 from message start: Float32Array-aligned
```

A FRAME echoes the `seq` and `timestampMs` of the pose it simulated, so RTT equals now minus the echoed timestamp. Replay `frames.bin` stores the same FRAME payloads behind a file header (`'VTOR'`, version, vertexCount, frameCount, fps, simMeshHash), so one decoder handles both.

### 9.3 Flow control, sessions, security

- **Client.** At most `maxInFlight` (2) POSE messages are unacknowledged. A newer pose replaces the pending one. The client also checks `WebSocket.bufferedAmount`. A FRAME with a `seq` lower than the last applied one is discarded.
- **Gateway.**
  - Each session has one pose slot, where the newest pose wins. Drops are counted.
  - Idle timeout is 30 s and heartbeats run every 5 s.
  - A resumed session must reconnect within a 10 s grace window.
  - `destroySession` runs on close or timeout.
  - The session cap is configurable (initially 1).
- **Auth.**
  - A Next.js route handler holds the API key server-side and mints a short-lived token: a signed JWT, valid 60 s, bound to the origin.
  - The gateway verifies the token, checks the origin, and enforces size limits (POSE = 336 B, control ≤ 8 KB) and a rate limit (≤ 60 POSE/s).
  - It validates finite floats, unit quaternions, a monotonic `seq` and known garment IDs and hashes.
  - Only `wss://` is accepted.

## 10. Rendering and compositing

### 10.1 Camera and alignment

- R3F uses a `PerspectiveCamera` with `fovY = 2·atan(h / 2fy)`.
- The principal point offset and any `object-fit: cover` crop are applied with `camera.setViewOffset`.
- The aspect ratio equals the video aspect.
- The canvas exactly covers the displayed video rectangle, with `alpha: true` and a transparent clear colour.

### 10.2 Draw order per frame

| Order | Pass | Material | Purpose |
|---|---|---|---|
| 0 | Depth proxies: head, neck, arms, hands, torso interior | `colorWrite: false`, `depthWrite: true` | Arms crossing the chest hide the garment behind them; the torso hides the garment's inner back faces |
| 1 | Garment | `MeshPhysicalMaterial` (sheen), `DoubleSide`, back faces darkened | Physics-deformed (or skinned fallback) garment |
| 2 | Mask cut | inside the garment shader | `alpha *= 1 − armFront`, where `armFront` = feathered body-skin mask ∧ arm proxy in front; zero alpha inside the face hull and hand proxies |
| 3 | Debug | `depthTest: false` | Landmarks, skeleton, axes, proxy and mesh wireframes |

- **Colour fidelity.** Textures use `SRGBColorSpace`, with `NeutralToneMapping` (ACES shifts hues and would change product colour).
- **Lighting.** A PMREM `RoomEnvironment` plus one key light. In M7, intensity and tint are estimated from face and neck luminance.

### 10.3 Geometry update (physics mode)

1. `provider.sample(t_render − delay, simBuf)` linearly interpolates between the two FRAMEs that bracket `t_render − delay`. The delay adapts to about one simulation interval.
2. Recompute the simulation vertex normals.
3. Evaluate the embedding into the existing `position` and `normal` attributes, set `needsUpdate`, and update the bounding sphere.
4. Set the garment object's matrix to `T_root`, from the current local pose estimate, not the simulated one.
5. In physics mode the garment is a plain `Mesh`. In skinned mode it is a `SkinnedMesh`. The two never mix, so skinning is never applied twice.

## 11. Frontend state and threading

| Data | Where | Update rate |
|---|---|---|
| Landmarks, `BodyPose`, proxy transforms, simulation buffers | `FrameBus` (mutable typed arrays + sequence counters), read in `useFrame` | Every frame, no React re-render |
| Camera status and errors, tracking state, physics status, FPS, latency | Zustand stores (`camera`, `tracking`, `garment`, `physics`, `debug`) | Throttled to about 4 Hz for the UI |
| WebSocket I/O, decode, jitter buffer | Transport Web Worker; buffers are transferred and pooled | Network rate |
| MediaPipe | Main thread at first (the prototype measured 29.4 fps); moved to a worker only if M8 profiling justifies it | Camera rate |

## 12. Performance budget (initial targets, to be measured)

| Stage | Budget |
|---|---|
| Pose + selfie mask (GPU delegate, 720p) | ≤ 20 ms |
| Multiclass mask, every 3rd frame | ≤ 10 ms amortized |
| Body fit + proxies | ≤ 1 ms |
| Embedding + normals (≤ 30k render vertices) | ≤ 2 ms |
| Render | ≤ 8 ms |
| Server: simulation per output frame, readback | ≤ 33 ms (goal ≤ 16 ms), ≤ 1 ms |
| Network RTT (same region) | ≤ 50 ms |
| FRAME size at 2,000 vertices | 24,064 B as Float32; about 12 KB with int16 (M8) |

## 13. Testing strategy

| Level | Tool | What |
|---|---|---|
| Unit (TS) | Vitest | Coordinate conversion, root solve, One Euro filter, tracking state, swing-twist, embedding, protocol codec (golden vectors) |
| Unit (C++) | GoogleTest | Mesh loading and validation, session lifecycle, latest-wins slot, codec (same golden vectors), reset |
| Unit (Python) | pytest | Gateway validation, auth, session timeouts, codec, validator checks on fixture meshes |
| Asset | `validate_garment.py` | All G and S checks on every garment version |
| Physics | Colab notebook + `vto_sim_replay` | Gravity, sphere and capsule contact, the 7 recorded clips, penetration statistics, reproducibility |
| E2E | Playwright with Chrome `--use-fake-device-for-media-stream --use-file-for-fake-video-capture` (local clips only) | Camera start and stop, errors, tracking, replay, degraded modes |
| Soak | Live service | 30 min, reconnect, solver crash, `tc netem` delay and loss |

## 14. Repository layout

The layout follows spec §15. Additions are marked `+`.

```
virtual-try-on-2/
  frontend/
    app/try-on/page.tsx · app/viewer/page.tsx+ · app/api/physics-token/route.ts+
    components/ WebcamView · TryOnScene · GarmentRenderer · GarmentSelector · BodyOcclusion · DebugPanel · CalibrationOverlay+
    hooks/ useWebcam · usePoseTracking · useBodyFitting · usePhysicsConnection
    lib/ pose/ body/ garments/ physics/ rendering/ transport/ store/+
    public/ models/{garments,body,mediapipe}/ textures/ replay/
  physics-engine/ CMakeLists.txt · include/vto/solver.h · src/{PhysicsEngine,GarmentSimulation,BodyCollider,SimulationSession}.cpp · src/server/+ · tools/vto_sim_replay+ · tests/
  backend/ app/{main,websocket,session_manager,solver_bridge,protocol+,auth+}.py · tests/+ · requirements.txt
  deploy/+ Dockerfile.solver · Dockerfile.gateway · compose.yaml · Caddyfile
  notebooks/physx_cloth_simulation.ipynb
  tools/ blender/ · asset_validation/ · mesh_processing/ · calibration/+
  assets/ source-images/ · garment-models/ · simulation-meshes/ · metadata/ · body/+
  docs/ ARCHITECTURE · ASSET_PIPELINE · PHYSX_SETUP · COLAB_SETUP · API_PROTOCOL · DEPLOYMENT · BENCHMARKS+ · LIMITATIONS+
  IMPLEMENTATION_PLAN.md · TASKS.md · README.md
```
