# Kimi Hsu (許宸碩) | Engineering Portfolio

<div align="center">

[![Live Portfolio](https://img.shields.io/badge/Live%20Website-ihave2brush.github.io-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ihave2brush.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kimi%20Hsu-0077b5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kimi-hsu)
[![Email](https://img.shields.io/badge/Contact-Email%20Me-0ea5e9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kimihsu.ntur@gmail.com)

<br>

**Autonomous Systems & Mechatronics Engineer | M.S. at National Taiwan University (NTU)**  
*Bridging Deep Learning Perception, Nonlinear Controls, and Embedded Firmware for Next-Generation Mobility & Robotics.*

</div>

---

## ⚡ Overview

This repository hosts the source code for my personal engineering portfolio deployed at **[ihave2brush.github.io](https://ihave2brush.github.io/)**.

It highlights key engineering projects spanning **FSAE Formula Autonomous Racing**, **High-Speed PMSM Dynamometer Root Cause Analysis (RCA)**, **ESP32 Firmware Co-Design**, and **Bio-Inspired Robotics Control**.

---

## 🏎️ Featured Engineering Highlights

- **🏁 NTU Racing: IMU-Assisted Vision & BEV EKF SLAM Pipeline**  
  *Team Captain & Perception Lead (Formula SAE Autonomous)*  
  - Decoupled camera pitch variations ($67^\circ$ down-tilt) using 60Hz Gyroflow IMU telemetry, reducing velocity variance from `STD 6.18 m/s → 2.03 m/s`.
  - Implemented Homography Bird's-Eye-View (BEV) and EKF SLAM with Delaunay triangulation for real-time track boundary mapping.

- **⚡ PMSM Dynamic Modeling & Dyno Root Cause Analysis (RCA)**  
  *System Dynamics & Motor Controls (20,000 RPM Fischer Dyno)*  
  - Derived Euler-Lagrange MIMO impedance matrix; isolated high-speed damping ratio drop ($\zeta = 1.0 \rightarrow 0.0382$) causing 1,333 Hz resonance.
  - Performed Park transform and FFT spectral analysis to diagnose $d$-axis drift, preventing 18A overcurrent trips.

- **⛵ AeroRider: Autonomous Sail-Rover & Firmware Co-Design**  
  *Embedded Firmware & Sensor Fusion (ESP32 / PlatformIO)*  
  - Engineered modular C++ Finite State Machine (FSM) with a 1.2s sliding-window turbulence filter on hot-wire anemometers.
  - Compensated steering asymmetry with software Ackermann bias, achieving the sole **100/100 perfect score** in competition.

- **🦾 Bio-Inspired OENN & OEANFIS Surgical Catheter Robot Control**  
  *Nonlinear Controls & Neural Networks (MATLAB / Simulink)*  
  - Developed Orthogonal Endocrine Neural Network (OENN) using Chebyshev polynomials to suppress nonlinear hysteresis.
  - Integrated 1st-order Sugeno fuzzy inference (OEANFIS) for real-time adaptive PID gain self-tuning.

---

## 🛠️ Tech Stack & Tooling

```
Languages & FW  : C/C++, Python, MATLAB/Simulink, FreeRTOS
Perception & AI : OpenCV, YOLO (ONNX/TensorRT), Homography BEV, EKF SLAM, OENN
Hardware & Dyno : ESP32, STM32, CAN Bus, ADS1115, Fischer 20k RPM Dynamometer
Web Portfolio   : HTML5, Modern CSS, Tailwind CSS, SVG Graphics
```

---

<div align="center">

© 2026 Kimi Hsu (許宸碩). All Rights Reserved.  
Hosted on GitHub Pages • [Visit Portfolio Website](https://ihave2brush.github.io/)

</div>
