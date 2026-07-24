# 🎨✨ Drawing Comes Alive — Skeletal Rigging Wizard

> **Turn Hand-Drawn Paper Sketches into Animated 2D/3D Characters Using Computer Vision, Skeletal Rigging & Interactive WebGL Physics**

---

## 📌 Executive Overview

**Drawing Comes Alive** (Draw & Animate) is an interactive, wizard-guided web application designed to bring physical drawings to life. Users learn to draw characters (fish, airplanes, rockets, butterflies) on paper, hold them up to their webcam, automatically extract and segment the drawing from the background, apply procedural 2D skeletal rigging, and animate their creation in dynamic WebGL environments.

---

## ✨ Features & Wizard Pipeline

- ✏️ **Step 1: Interactive Drawing Guides**: Step-by-step canvas drawing tutorials for 4 character categories:
  - 🐠 **Fish** (Swimming & fin motion)
  - ✈️ **Airplane** (Flight dynamics & propeller rotation)
  - 🚀 **Rocket** (Space launch & particle thrusters)
  - 🦋 **Butterfly** (Flapping wing kinematics)
- 📷 **Step 2: High-Resolution Webcam Capture & Upload**: Live WebRTC video feed integration with alignment overlays or file upload fallback.
- ✂️ **Step 3: Automated Subject Isolation & Skeletal Rigging**:
  - **Thresholding & Contour Extraction**: Computer vision background separation.
  - **Mesh Triangulation**: Generates 2D Delaunay mesh structures.
  - **Skeletal Bone Binding**: Automatically assigns bone nodes and vertex weights for fluid organic deformation.
- 🌊 **Step 4: Interactive Dynamic Environments**:
  - 🌊 **Underwater Scene** (Bubble particles & swimming wave physics)
  - 🌸 **Garden Scene** (Flower petals & gentle breeze vector field)
  - 🌌 **Space Scene** (Stars, nebula particles & thruster smoke)
  - 🌤️ **Sky & Clouds** (Cloud drift & altitude physics)
  - 🏙️ **Cyberpunk City** (Neon glow & futuristic cityscapes)
  - 🏞️ **Mountain Landscape** (Sunlight flare & natural terrain)

---

## 🏗️ System Architecture & Rigging Pipeline

```mermaid
flowchart TD
    A[Paper Drawing via Webcam / File Upload] --> B[Computer Vision Segmentation Engine]
    B --> C[Alpha Masking & Contour Boundary Extraction]
    
    C --> D[Delaunay 2D Mesh Triangulation]
    D --> E[Procedural Skeletal Bone Binding & Weight Allocation]
    
    E --> F[Kinematic Animation Engine\nWave Math & Bone Deformation]
    F --> G[WebGL Scene Renderer & Particle System]
    
    G --> H[Interactive Environment Canvas\nUnderwater / Space / Garden / Cyberpunk]
```

### Skeletal Deformation Mechanics

```
    [Head Node]
        │
    [Spine 1] ─── [Wing Left]
        │
    [Spine 2] ─── [Wing Right]
        │
    [Tail Node]
```

- **Deformation Algorithm**: Forward/Inverse Kinematic bone transformations applying sine wave vertex displacements ($\sin(\omega t + \phi)$) across mesh indices.

---

## 🚀 Quickstart: Running Locally

Because browsers require secure contexts for WebRTC camera streams, **run a local HTTP server** instead of opening raw HTML files (`file://`).

### Option 1: Python HTTP Server (Recommended)
```bash
# 1. Navigate to the project directory
cd c:/Users/JITHIIN/Downloads/draw-and-animate

# 2. Start Python server
python -m http.server 8000
```
👉 Open **`http://localhost:8000`** in your browser (Chrome, Edge, Safari, Firefox).

### Option 2: Node.js / NPM
```bash
npx http-server -p 8000
```

---

## 📁 Repository Directory Structure

```
draw-and-animate/
├── index.html                  # Main application wizard HTML shell
├── assets/                     # Application JavaScript, CSS & Background Textures
│   ├── index-dh0mtu5n.js       # Core vision segmentation & skeletal rigging engine
│   ├── index-z0etg3rw.css      # Dark-mode glassmorphic theme
│   ├── garden_bg.png           # Garden environment texture
│   ├── space_bg.png            # Space environment texture
│   ├── underwater_bg.png       # Underwater environment texture
│   ├── sky_bg.png              # Sky environment texture
│   ├── cyber_bg.png            # Cyberpunk environment texture
│   └── landscape_bg.png        # Mountain environment texture
├── samples/                    # Pre-packaged sample character drawings
├── favicon.svg                 # Application branding icon
├── README.md                   # System Architecture & Documentation
└── .gitignore                  # Exclusion rules for local builds
```

---

## 📜 License
MIT License — Open Source for creative coding and educational robotics/vision applications.
