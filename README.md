# RoadSense ADAS | Contextual Hazard Arbitration Cockpit

**Author:** Void / Mitadru Karmakar

---

## 🚀 Overview
**RoadSense ADAS** is a real-time monocular Advanced Driver Assistance System designed for unstructured Indian traffic. It combines 8-class object detection (YOLO / TensorRT 11 FP16), tri-regime monocular depth estimation, Dual-EMA spatial tracking with least-squares velocity estimation, the **Contextual Hazard Arbitration Module (CHAM)**, a 30 m top-down ego-corridor radar HUD, and zero-lag browser camera ingestion supporting local PC webcams (including external USB webcams) and mobile phone dashcams. *(See [Algorithmic & Telemetry Specification](ARCHITECTURE.md) and [Model Weights & Large Files Guide](MODELS.md)).*

---

## 1. Model Training & Pipeline Workflow (Kaggle Notebook)
* **Execution Environment:** Cloud-based Kaggle Notebooks utilizing GPU hardware accelerators for custom dataset training on the India Driving Dataset (IDD) augmented with road-surface anomaly corpora (250 epochs, SGD, `imgsz=640`).
* **Perception Scope (8 Classes):** Configured Ultralytics YOLO to detect `auto_rickshaw`, `bus_truck`, `car`, `two_wheeler`, `pedestrian`, `stray_animal`, `pothole`, and `speed_bump`.
* **Artifact Generation:** Final trained weights exported as `best.pt` for local workspace deployment. *(See [Model Weights & Large Files Guide](MODELS.md) for external download links and workspace setup instructions).*

---

## 2. Model Conversion Pipeline (`best.pt` -> `best.engine`)
* **PyTorch Training Source (`best.pt`):**
  * Format: Native PyTorch weights file (Downloadable via [MODELS.md](MODELS.md)).
  * Usage: Primary baseline model trained on custom unstructured road dataset.
* **TensorRT 11 Mixed-Precision FP16 Compilation (`quantize=16`):**
  * Exports `best.pt` through ONNX (opset 18 + `onnxslim`) and compiles an optimized NVIDIA TensorRT engine using ModelOpt FP16 Tensor Core quantization while preserving FP32 output box coordinates.
  * One-Line Export Command:
    ```powershell
    python -c "from ultralytics import YOLO; YOLO('best.pt').export(format='engine', imgsz=640, quantize=16, device=0)"
    ```

---

## 3. Modular Backend & Frontend Architecture (VS Code Workspace)
*(For complete mathematical formulations, CHAM arbitration equations, and dormant DGC/DGI diagnostic instructions, see [`ARCHITECTURE.md`](ARCHITECTURE.md)).*

### 🖥️ Backend (`app.py` + Modular Engine)
* **`config.py`:** Centralizes camera geometry (`f = 720 px`, `H = 1.45 m`, `horizon = 0.46H`, `W_ego = 1.65 m`, range `1.8–55.0 m`, lateral `±12.0 m`), CHAM weights, and an optional comment toggle (`ENABLE_DGC`) for Dual-Geometry Consistency (DGI) metrics (see [`ARCHITECTURE.md`](ARCHITECTURE.md)).
* **`detector.py` (`ObjectDetector`):** Automatically prioritizes the compiled TensorRT GPU engine (`best.engine`), falling back to PyTorch CUDA FP16, ONNX Runtime, or OpenVINO CPU. Masks out the ego-vehicle hood (`ny2 >= 0.93`), applies confidence-ordered NMS and nested containment merging (`>= 0.78`), and suppresses rider-on-two-wheeler pedestrian artifacts.
* **`tracker.py` (`SpatialTracker`):**
  * Computes real-world longitudinal depth ($z$) via tri-regime optical-scale and ground-plane homography fusion, plus lateral offset ($x$).
  * Executes global best-pair 1-to-1 track association, **Dual-EMA coordinate and center-size box smoothing**, **8-frame least-squares velocity estimation**, and **5-frame TTL track coasting** (`3` frames on live camera) to eliminate bounding-box jitter and blinking.
* **`arbitration.py` (`ContextualHazardArbitrator` - CHAM):**
  * Combines 5-factor base risk ($R_i$), pairwise neighbor interaction ($I_{ij}, R_i^{\text{context}}$), and merged-interval Avoidance-Space Risk ($ASR_i$) into $R_i^{\text{final}}$.
  * Enforces Algorithm 1 temporal arbitration (sliding-window persistence $P_i > 0.35$, risk-margin switching $\delta = 0.06$, critical TTC override $\tau_{\text{override}} = 1.8\text{ s}$) across 4 hysteresis-locked warning tiers (`Low`, `Caution`, `High`, `Critical`).
* **`renderer.py` & `benchmark.py`:** Draws priority de-cluttered HUD brackets, frames binary WebSocket video packets (`[4B meta_len][UTF-8 JSON][raw JPEG]`), and logs per-frame CHAM vs. Naive Closest-Distance & Min-TTC metrics for 1-click CSV export (`/export_benchmark_csv`).
* **`app.py`:** Runs non-blocking async YOLO video streaming (`/ws/live/{job_id}`) with BDP-scaled credit flow control and 1 ms Windows timer pacing, alongside unified live camera ingestion (`/ws/camera/{mode}/{session_id}`) using a `maxsize=1` freshest-frame drop queue.

### 🌐 Frontend (`templates/index.html`, `static/css/styles.css`, `static/js/cockpit.js`)
* **Tailwind CSS Cockpit Dashboard:** High-contrast responsive instrument layout fitting desktop monitors, 720p/768p laptops, tablets, and mobile phones.
* **Hardened Hardware Isolation & USB Webcam Picker:** Automatically isolates PC vs. mobile camera controls and provides a live webcam selector (`#cameraSelect`) supporting built-in laptop cameras and external USB webcams (such as HP w200) with automatic un-mirroring for road-facing cameras.
* **Binary Video & Hardware `<video>` Camera HUD:** Decodes video streams off the main thread via `createImageBitmap()`, renders live camera feeds directly in a hardware-accelerated `<video>` element with an unthrottled transparent HUD `<canvas>`, and measures true sensor FPS via W3C `requestVideoFrameCallback()` alongside live AI Hz.
* **Dynamic HUD & 30 m Ego-Corridor Radar:** Renders threat-tier corner brackets (Red = Critical, Orange = High, Amber = Caution, Cyan = Low), directional audio-visual alerts, and a semicircular 30 m ego-corridor radar projection.
* **Dormant DGC Diagnostic Layer:** Uncommenting `ENABLE_DGC: bool = True` in `config.py` awakens Module #5 in the System Specification modal, live `DGI` / `Conf %` HUD readouts, and four `dgc_*` CSV benchmark columns (see [`ARCHITECTURE.md`](ARCHITECTURE.md)).

---

## 4. Local Automation & Startup (`run.bat`)
Automated batch script to launch the FastAPI backend, wait for HTTP 200 GPU warmup on `/health`, and start the HTTP/2 Cloudflare Quick Tunnel:

```bat
@echo off
TITLE RoadSense ADAS Launcher
color 0A

echo ========================================================
echo   1. CLEANING UP STALE TUNNELS...
echo ========================================================
taskkill /F /IM cloudflared.exe >nul 2>&1

echo ========================================================
echo   2. STARTING ADAS FASTAPI BACKEND...
echo ========================================================
start "ADAS Backend" cmd /k "python app.py"

echo ========================================================
echo   3. WAITING FOR GPU WARMUP (HTTP 200 ON /health)...
echo ========================================================
:WAIT_LOOP
timeout /t 1 /nobreak > nul
curl -sf -o nul http://127.0.0.1:8000/health
if %errorlevel% neq 0 (
    echo    [Waiting for model warmup on 127.0.0.1:8000...]
    goto WAIT_LOOP
)

echo.
echo [SUCCESS] Backend and GPU warmup ready on http://127.0.0.1:8000!
timeout /t 1 /nobreak > nul

echo ========================================================
echo   4. LAUNCHING CLOUDFLARE QUICK TUNNEL (HTTP/2)...
echo ========================================================
set "CF_BIN="
if exist ".\cloudflared.exe" set "CF_BIN=.\cloudflared.exe"
if not defined CF_BIN if exist "..\cloudflared.exe" set "CF_BIN=..\cloudflared.exe"
if not defined CF_BIN set "CF_BIN=cloudflared"

start "Cloudflare Tunnel" cmd /k "%CF_BIN% tunnel --url http://127.0.0.1:8000 --protocol http2 --no-autoupdate"

echo.
echo RoadSense ADAS and Cloudflare Tunnel are live.
echo Wait ~5 seconds after copying the .trycloudflare.com link before opening on mobile.
pause
