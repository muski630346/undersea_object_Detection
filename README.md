# 🌊 DeepScan — Underwater Object Detection

## Setup (5 minutes, zero installs needed)

### Step 1 — Install Node.js
Download from **https://nodejs.org** → choose the LTS version → install it.

### Step 2 — Get your FREE Groq API Key
1. Go to **https://console.groq.com/keys**
2. Sign up (free, no credit card)
3. Click **Create API Key**
4. Copy the key — it starts with `gsk_...`

### Step 3 — Run the server
Open a terminal in this folder and run:
```
node server.js
```
You should see:
```
╔══════════════════════════════════════════════╗
║   DeepScan · Underwater Detection Server    ║
╠══════════════════════════════════════════════╣
║   Running at: http://localhost:3000          ║
╚══════════════════════════════════════════════╝
```

### Step 4 — Open in browser
Go to **http://localhost:3000**

### Step 5 — Use it
1. Paste your `gsk_...` key in the API Key field (dot turns green)
2. Drop an underwater image into the drop zone
3. Click **▶ ANALYSE DEPTH SCAN** for instant simulated results
4. Click **🤖 AI VISION SCAN · 2-PASS** for real AI detection

---

## Features
- **Detection** — Drop any underwater image, get bounding boxes + confidence scores
- **AI Vision Scan** — 2-pass Groq Llama 4 Scout vision model for maximum accuracy
- **▶ Play Layer** — Webcam or video file with live real-time detection overlay
- **⊕ Tug Layer** — Drag and resize bounding boxes interactively, export as JSON
- **Training Charts** — mAP curves, loss curves, precision/recall over 300 epochs
- **Evaluation** — Confusion matrix, P-R curves, per-class metrics
- **Layer Analytics** — CAM heatmaps, gradient flow, VKConv kernel weights

## Classes Detected
holothurian · echinus · scallop · starfish · fish · corals · diver · debris

## Troubleshooting

| Problem | Fix |
|---|---|
| "Failed to fetch" | Make sure `node server.js` is running |
| Button not lighting up | Enter Groq API key AND drop an image |
| Red dot in nav | Server is offline — run `node server.js` |
| Invalid API key error | Get fresh key at console.groq.com/keys |
