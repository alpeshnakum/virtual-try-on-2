# Tech Stack: What Is Used For What

This is a plain summary. Locations and details are in the technology map in [`IMPLEMENTATION_PLAN.md`](../IMPLEMENTATION_PLAN.md) §4.

## 1. In the browser (user's PC)

| Tool | Used for |
|---|---|
| **Next.js + React + TypeScript** | The app itself. The `/try-on` page has buttons, the garment list, status and the debug panel. The `/viewer` page is for checking garment models |
| **WebRTC `getUserMedia`** | Opens the webcam |
| **MediaPipe Pose Landmarker** | Finds 33 body points in every frame (shoulders, elbows, wrists, hips and others), each with a confidence score |
| **MediaPipe Image Segmenter** | Produces person and arm-skin masks so arms can appear in front of the shirt |
| **One Euro filter** (ported from the prototype) | Smooths the body points to remove jitter |
| **Body fitting** (own code) | Turns the points into a 3D body (torso turn, arm angles, position, body size) and places the invisible collision capsules around the torso and arms |
| **Three.js + React Three Fiber + Drei** | Draws the 3D garment over the video. Also loads the GLB file and handles the camera, lights and debug wireframes |
| **Zustand** | Holds app state: camera on or off, selected garment, size, colour and connection status |
| **Web Worker** | Handles network messages in the background so the video stays smooth |

## 2. Garment preparation (offline, once per garment)

| Tool | Used for |
|---|---|
| **Product JPGs + size chart** | Source of the garment's look (colours, print) and its real dimensions |
| **CLO 3D / Marvelous Designer** | Builds a real sewn T-shirt (front, back and sleeves) and drapes it on a standard mannequin |
| **rembg** (ported from the prototype) | Removes the photo background so the print and colours can be used as the texture |
| **Blender** | Repairs the mesh, fixes normals, sets UVs and the texture, adds bones (rigging) and exports the high-detail GLB |
| **Python + trimesh + pymeshlab** | Builds the low-detail physics mesh (1,000–3,000 vertices) and the mapping from it to the high-detail mesh. It also validates the garment: real openings, a proper shell and correct sizes |

## 3. Physics simulation

| Tool | Used for |
|---|---|
| **NVIDIA PhysX 5.13** (`PxDeformableSurface`) | The cloth simulation: gravity, folds, stretch and collision with the body capsules |
| **C++ + CMake + CUDA 12.8** | Builds our solver program around PhysX. It runs only on an NVIDIA GPU |
| **Google Colab** | Used only for testing. It builds PhysX, runs the cloth on recorded body movements and saves results and benchmarks. It cannot run the live service |
| **Google Drive** | Keeps the PhysX build and the results between Colab sessions |

## 4. Live server (M6)

| Tool | Used for |
|---|---|
| **Rented GPU VM** (T4 / L4 class) | Runs the physics live, because Colab does not allow it and the local PC has no NVIDIA GPU |
| **FastAPI** | The gateway in front of the solver. It handles login tokens, input checks, sessions and timeouts |
| **WebSocket (binary)** | The browser sends the body pose about 30 times a second. The server sends back the cloth vertex positions |
| **Docker + Caddy** | Packages and deploys the server with HTTPS |

## 5. Testing and calibration

| Tool | Used for |
|---|---|
| **OpenCV** | Measures the webcam lens once, so the 3D garment lines up exactly with the video |
| **Vitest / Playwright / pytest / GoogleTest** | Automated tests for the browser code, full app runs with a fake camera, the server and the solver |

## How it connects

```
Webcam → MediaPipe (body points) → body fitting (3D body + capsules)
      → PhysX on GPU (cloth moves against the capsules)
      → Three.js (maps cloth onto the detailed textured shirt, hides parts behind arms)
      → drawn over the live video
```

The video stays on the PC. Only the body pose numbers go to the physics server.
