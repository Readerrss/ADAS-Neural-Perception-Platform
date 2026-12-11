# Model Weights & Large Files

Due to GitHub's file size limits, trained model checkpoints and compiled TensorRT engines (`best.pt` and `best.engine`) are hosted externally.

Download the required model files from the Google Drive repository:

👉 **[Download Model Weights & Engines (Google Drive)](https://drive.google.com/drive/folders/1z-5atlzDQsm5Sv25egvtrrqg3YRIArFQ)**

---

## Setup Instructions

1. **Download Artifacts:** Open the Google Drive link above and download `best.pt` (and `best.engine` if running on a matching NVIDIA RTX 3050 GPU with TensorRT 11).
2. **Place in Project Root:** Move the downloaded files directly into the root **`adas-project/`** folder.
3. **Compile TensorRT Engine Locally (Recommended):** TensorRT `.engine` files are tied to the exact GPU architecture and TensorRT version. To compile an optimized mixed-precision FP16 engine from `best.pt` on your own NVIDIA GPU, run:
   ```powershell
   python -c "from ultralytics import YOLO; YOLO('best.pt').export(format='engine', imgsz=640, quantize=16, device=0)"
4. **Verify Structure:** Ensure your local workspace matches this configuration before launching:

```adas-project/
├── app.py                  <-- (FastAPI server & WebSocket pipelines)
├── arbitration.py          <-- (Contextual Hazard Arbitration Module)
├── benchmark.py            <-- (CHAM vs Naive CSV benchmark tracker)
├── best.engine             <-- (Place compiled TensorRT engine here)
├── best.pt                 <-- (Place PyTorch master weights here)
├── classes.json            <-- (8 target road hazard classes)
├── config.py               <-- (Calibration, CHAM weights & thresholds)
├── detector.py             <-- (Model loader, NMS & rider pruning)
├── renderer.py             <-- (OpenCV HUD brackets & binary framing)
├── requirements.txt        <-- (Python package dependencies)
├── run.bat                 <-- (Automated backend + Cloudflare launcher)
├── tracker.py              <-- (Dual-cue depth, 1-to-1 tracking & LSQ velocity)
├── uploads/
├── static/
│   ├── css/
│   │   └── styles.css      <-- (Responsive cockpit & fullscreen styles)
│   └── js/
│       └── cockpit.js      <-- (Binary video decoder, camera HUD & radar)
└── templates/
    └── index.html          <-- (Main cockpit UI)```
