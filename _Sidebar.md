# RoboTech2025-PenPlotter 

<div align="center">

| 📖 **Navigation**                  | ![Banner](pictures/images/banner.jpg) |
|------------------------------------|---------------------------------------|
| [🏠 Home](#)                       |                                       |
| [🚀 Setup Guide](Setup-Guide)  |                                       |
| [🎨 Usage Examples](Usage-Examples)    |                                       |
| [⚙️ Hardware Specs](Hardware-Specs)       |                                       |
| [💾 Workflow Explained](CI-CD-Workflow)  | |
| [❓ Troubleshooting](Troubleshooting)    | |

</div>

---

## 📌 Project Overview

**RoboTech2025-PenPlotter** is an open-source 2D drawing robot that transforms digital images into physical artwork using precise G-code controlled movements. Designed for the RoboTech 2025 Fair, this system combines:

### ✨ Key Features
- **Dual Conversion Workflows**  
  ✅ *Automated Path*: Python scripts for direct JPG → SVG → G-code conversion  
  ✅ *Manual Path*: Integration with picsvg/Inkscape/jscut for advanced customization  

- **Hardware Specifications**  
  - **Motion System**: 28byj-48 stepper motor with ULN2003 driver
  - **Drawing Tool**: Compatible with pens, markers, or engraving attachments  
  - **Frame**: 3D-printed modular design (300x300mm workspace)  

- **Smart Features**  
  - ESP32 wireless control option  
  - Runtime estimation algorithm  
  - Auto-calibration test patterns  

### 🧩 Technical Stack
| Component       | Technology Used           |
|-----------------|---------------------------|
| Image Processing| OpenCV + Pillow           |
| SVG Conversion  | Aspose.Words              | 
| Motion Control  | GRBL 1.1f (Arduino)       |
| Wireless Comms  | WebSockets (ESP8266/32)   |

### 🎯 Project Goals
1. Provide an accessible open-source pen plotter platform  
2. Demonstrate image-to-physical conversion workflows  
3. Support both educational and artistic applications  

*"From pixels to paper with precision"*  

---

<!-- Custom Footer -->
<div align="center">

📅 **Last Updated**: 2025-05-15  
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Wiki](https://img.shields.io/badge/📖-Wiki-blue)](https://github.com/mochi-002/RoboTech2025-PenPlotter/wiki)

**Project Maintainers**:  
[mochi-002](https://github.com/mochi-002)  
📧 mohamed.002.mochi@gmail.com  

</div>