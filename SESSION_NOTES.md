# Depth-Anything-V2 — Usability Check Session Notes

**Date:** 2026-06-23
**Goal:** Verify Depth-Anything-V2 runs safely on this laptop (in an isolated CUDA Docker
container, no risk to host), as a precursor to deploying it in a ROS2 Jazzy container with a
real-time `image_raw` wrapper node.

---

## TL;DR

✅ **Phase 1 passed.** The model runs on the GPU inside Docker, is fast, and uses almost no
VRAM. Real-time ROS2 use is feasible. Host Python was never touched.

---

## Environment discovered

| Component | Detail |
|---|---|
| GPU | NVIDIA GeForce RTX 3060 **Laptop**, 6 GB VRAM, compute capability sm_86 |
| Driver | 595.71.05 (supports up to CUDA 13.2) |
| Docker | 29.4.2, with NVIDIA runtime + CDI already configured (`--gpus all` works) |
| Host Python | 3.12.3 via pyenv (left untouched) |
| Disk | ~79 GB free on `/` |
| Cached images | `osrf/ros:jazzy-desktop-full`, `robot-dev-ros2:latest` (useful for Phase 2) |

## Codebase notes

- Inference entry points: [run.py](run.py) (images), [run_video.py](run_video.py) (video),
  [app.py](app.py) (Gradio demo).
- Core API: `DepthAnythingV2(**cfg).infer_image(bgr_image, input_size)` → returns an
  `HxW` float32 **relative** depth array. See [depth_anything_v2/dpt.py](depth_anything_v2/dpt.py).
- Declared deps ([requirements.txt](requirements.txt)): `torch`, `torchvision`,
  `opencv-python`, `matplotlib`, `gradio`, `gradio_imageslider`.
- Model sizes: Small/vits (24.8M), Base/vitb (97.5M), Large/vitl (335M). Giant/vitg not released.
  All fit in 6 GB for inference.
- Metric (true-meters) models live in [metric_depth/](metric_depth/) and use **separate
  checkpoints** trained per-domain (indoor *Hypersim*, outdoor *VKITTI*).

## What was done

1. Pulled the official CUDA image `pytorch/pytorch:2.5.1-cuda12.4-cudnn9-runtime` (~clean, isolated).
2. Downloaded the **Small** checkpoint → `checkpoints/depth_anything_v2_vits.pth` (95 MB).
3. Confirmed GPU passthrough inside the container:
   `torch.cuda.is_available() == True`, device = RTX 3060 Laptop.
4. Ran a smoke test (warmup + 10-iteration timing) on `assets/examples/demo01.jpg`
   (2048×1362), saved a side-by-side visualization to `vis_depth/smoke_out.png`.
   The depth map is correct (near = bright, far = dark).

### Exact command used

```bash
docker run --rm --gpus all \
  -v "$PWD":/workspace -w /workspace \
  pytorch/pytorch:2.5.1-cuda12.4-cudnn9-runtime \
  bash -lc "pip install -q opencv-python-headless matplotlib; python smoke_test.py assets/examples/demo01.jpg"
```

> Note: the runtime image already has `torch`/`torchvision`. Only `opencv-python-headless`
> and `matplotlib` needed installing on top.

## Results (RTX 3060 Laptop, Small model, input_size=518)

| Metric | Value |
|---|---|
| torch / CUDA | 2.5.1+cu124, CUDA available ✓ |
| Avg inference | **108 ms (~9.3 FPS)** on a 2048×1362 image |
| Peak VRAM | **348 MB** allocated / 459 MB reserved (of 6 GB) |
| Output | Correct depth map, `vis_depth/smoke_out.png` |

Implication: on typical camera resolutions (640×480, 1280×720) this will run well above
real-time, with negligible VRAM — safe for the laptop.

### Benign warnings seen (not errors)
- `xFormers not available` — falls back to standard attention. Harmless.
- `torch.load weights_only=False` FutureWarning — fine for the official checkpoint.

## Artifacts created in the repo

- `checkpoints/depth_anything_v2_vits.pth` — Small model (95 MB). Keep for reuse.
- `vis_depth/smoke_out.png` — the verification image.
- `depth_anything_v2/**/__pycache__/` — Python bytecode caches (safe to delete).
- A stray empty root-owned `smoke_test.py` was created by a Docker bind mount and **has been
  removed**. (The actual smoke-test script lives in the session scratchpad, not the repo.)

---

## Phase 2 — planned next steps (not yet done)

**Decision made:** depth output should be **metric (meters)** → use `metric_depth/` models, not
the relative model tested here.

1. **Image:** extend the cached `osrf/ros:jazzy-desktop-full` (Ubuntu 24.04 / Python 3.12) and
   `pip install` torch cu124 + deps → one image with ROS2 + CUDA + DAv2.
2. **Wrapper node (Python):** subscribe to `sensor_msgs/Image` on `image_raw` → `cv_bridge` →
   `infer_image()` → publish depth as `32FC1` (meters), plus an optional colorized `bgr8` for
   RViz. Load the model once, keep it GPU-resident.
3. **Run** with `--gpus all` and appropriate ROS2 networking (host net or DDS config) so it
   joins the existing graph.
4. Pick the metric checkpoint matching the camera's environment (indoor Hypersim vs outdoor VKITTI).

ROS2 workspace for the node: `/home/jinyang/repo/handpose3d/ros2_ws`.
