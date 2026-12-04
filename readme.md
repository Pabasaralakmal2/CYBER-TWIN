<div align="center">
  
<img width="460" alt="hero_banner" src="https://github.com/user-attachments/assets/d0e9b5e6-e5b8-47ff-b3e1-58114f7a6735" />

  
# 🤖 CYBER-TWIN // 3D Photorealistic Robotic Arm Studio

### Real-Time 1080p Browser Hand Teleoperation Powered by Three.js PBR & MediaPipe 3D World Landmarks

[](https://developer.mozilla.org/en-US/docs/Web/HTML)
[](https://threejs.org/)
[](https://developers.google.com/mediapipe)
[](https://webrtc.org/)
[License: MIT](https://www.google.com/search?q=LICENSE)

*Control a physically-based 3D industrial robotic arm in real time straight from your browser — zero installs, zero backend, 140+ FPS WebGL rendering.*

Live Demo Link : https://pabasaralakmal2.github.io/CYBER-TWIN/

</div>

## ✨ Overview

**CYBER-TWIN** is a self-contained HTML/CSS/JavaScript 3D robotics teleoperation studio that tracks your hands at up to **1080p @ 60 FPS** using **MediaPipe Tasks Vision** and maps them onto a realistic articulated 3D robotic arm built with **Three.js PBR**.

It supports both **live dual-hand webcam teleoperation** and an **interactive 3D simulation mode** with pose presets and manual 5-finger servo sliders.

## 📸 Preview

<img width="1910" height="932" alt="studio_screenshot" src="https://github.com/user-attachments/assets/72fd77f8-d0c6-4f34-96c3-f2b4a6b6172e" />


## 🚀 Key Features

- **Photorealistic 3D PBR Rendering:** Procedural brushed-titanium and carbon-fiber textures, studio environment reflections, soft shadows, glowing fiber-optic tendon conduits, and 3 switchable themes (**Titanium Cyan**, **Carbon Gold**, **Stealth Crimson**).
- **Analytical 3D Inverse Kinematics:** Rotary turntable pedestal base, harmonic-drive shoulder/elbow/wrist servo drums, telescoping chrome hydraulic piston, and dual forearm struts.
- **High-Accuracy 3D Metric Tracking:** Uses MediaPipe's true metric 3D `worldLandmarks` anchored to a smoothed 3D wrist position, with handedness-aware palm orientation for left and right hands.
- **Zero-Latency Smoothing & Gesture Recognition:** Dual **One-Euro 3D filters** paired with a **7-frame majority-vote classifier** using 3D joint angles, radial fingertip reach, and thumb abduction.
- **1080p Multi-Camera WebRTC + LightBoost:** Select any connected webcam from the top dropdown and toggle **LightBoost (`L`)** to brighten both the feed and the MediaPipe input in low light.
- **Interactive 3D Demo & Orbit Controls:** Drag to orbit, scroll to zoom, switch camera presets (**Hero / Front / Side / Hand**), or test poses (**Open, Fist, Peace V, Pinch, Thumb, Rock On**) and manual finger sliders without a camera.

## 📂 Project Structure

```text
cyber-twin-robotic-arm/
├── index.html
├── docs/
│   └── images/
│       ├── hero_banner.jpg
│       └── studio_screenshot.jpg
└── README.md
```

## 🛠️ Quick Start

### 🌐 GitHub Pages
1. Rename `robo_hand_studio.html` to `index.html` in the root of your repository.
2. Open **Settings → Pages** in GitHub.
3. Under **Source**, select **Deploy from a branch** → **`main`** → **`/ (root)`** and click **Save**.
4. Visit your live HTTPS site at `https://<your-username>.github.io/<your-repo-name>/`.

### 💻 Local Server
Start a local server in the project folder so the browser grants webcam and WebAssembly access:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/index.html`, pick your camera from the top dropdown, and click **Start Camera**.

## ⌨️ Controls & Shortcuts

| Key | Action |
| :---: | :--- |
| `C` | Toggle Operator Camera Feed panel |
| `H` | Toggle AR Hand Skeleton Mesh overlay |
| `L` | Toggle LightBoost |
| `T` | Cycle PBR Material Theme |
| `R` | Reset 3D Camera to Hero angle |
| **Mouse Drag / Scroll** | Orbit & zoom around the 3D robotic arm |

## 🔧 Troubleshooting

- **`NotReadableError: Could not start video source`:** Close any other app using your webcam (Windows Camera, OBS, Discord, Zoom, or Python scripts) and click **Start Camera** again.
- **Camera blocked on `file:///`:** Launch through `http://localhost:8000` or GitHub Pages (`https://`) instead of double-clicking the HTML file directly.
- **Low-light tracking:** Press **`L`** to enable **LightBoost**.

## 📄 License

This project is open-source under the [MIT License](https://www.google.com/search?q=LICENSE).
