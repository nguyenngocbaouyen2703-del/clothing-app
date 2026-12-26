# Clothing Recognition Web App (TensorFlow.js)

Interactive browser-based web app that classifies hand-drawn clothing items across the 10 **Fashion-MNIST** classes directly on the client side using **TensorFlow.js**.

### **[▶ Live Demo on GitHub Pages](https://nguyenngocbaouyen2703-del.github.io/clothing-app/)**

## Features

- **In-browser inference:** Loads a TensorFlow.js Layers model (`tfjs_fashion_model/model.json`) directly in the browser — no backend server needed.
- **Interactive drawing canvas:** `280 × 280` canvas with mouse/touch drawing and real-time debounced prediction.
- **Top class probabilities:** Displays ranked recognition results immediately as you draw.

## Repository Structure

```text
clothing-app/
├── index.html                  # UI, canvas logic, and TF.js inference pipeline
├── tfjs_fashion_model/
│   ├── model.json              # TensorFlow.js model architecture & manifest
│   └── group1-shard1of1.bin    # Quantized/binary model weights
└── README.md
```

## Run Locally

Because browsers block loading `model.json` over `file://`, serve the folder over HTTP:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Tech Stack

- HTML5 Canvas, CSS3, Vanilla JavaScript
- [TensorFlow.js](https://www.tensorflow.org/js) `v4.10.0`
- Hosted on GitHub Pages

## Related Repository

- [`ANN-fashion`](https://github.com/nguyenngocbaouyen2703-del/ANN-fashion) — Model training notebooks (ANN / QuickDraw-mixed CNN), ONNX exports, and Python desktop app

## Author

**Nguyen Ngoc Bao Uyen** — Robotics & AI Student, CTD – UEH