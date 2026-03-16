# Real-Time Leaf Detection with YOLOv8 + OpenCV

This project runs real-time leaf detection from your webcam using Ultralytics YOLOv8 and OpenCV.

## 1. Install Dependencies

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install ultralytics opencv-python torch
```

### Raspberry Pi / Linux (bash)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install ultralytics opencv-python torch
```

## 2. Put Your Leaf Model in the Project

Place your trained model file in this folder, for example:

- `best.pt`

If your model has a different name, pass it with `--model`.

## 3. Run the Program

```bash
python detect_leaves.py --model best.pt
```

The camera opens automatically using `cv2.VideoCapture(0)`.

## 4. Controls

- Press `q` to quit.

## 5. What You Will See

- Bounding box on each detected leaf
- Label shown as `Leaf`
- Confidence score shown as decimal (for example, `Leaf 0.87`)
- Real-time FPS and selected device overlay
- Terminal output prints `Leaf Detected` when at least one leaf is detected in a frame

## 6. Performance Tips (Laptop or Raspberry Pi)

Use a smaller image size and frame skipping for smoother performance:

```bash
python detect_leaves.py --model best.pt --imgsz 320 --frame-skip 1 --conf 0.55
```

Useful flags:

- `--imgsz 320` or `--imgsz 416` for faster inference
- `--frame-skip 1` or `--frame-skip 2` on low-power hardware
- `--device cpu` for Raspberry Pi
- `--device cuda:0` for NVIDIA GPU laptops

Full example for Raspberry Pi:

```bash
python detect_leaves.py --model best.pt --device cpu --imgsz 320 --frame-skip 2 --conf 0.6
```
