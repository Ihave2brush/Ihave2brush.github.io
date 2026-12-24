# Kimi Hsu (許宸碩) | Engineering Portfolio

<div align="center">

[![Live Portfolio](https://img.shields.io/badge/Portfolio-ihave2brush.github.io-007658?style=for-the-badge)](https://ihave2brush.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kimi%20Hsu-0077b5?style=for-the-badge)](https://www.linkedin.com/in/kimi-hsu)
[![Email](https://img.shields.io/badge/Email-kimihsu.ntur%40gmail.com-0f172a?style=for-the-badge)](mailto:kimihsu.ntur@gmail.com)

<br>

**M.S. in Mechanical Engineering (Design Division), National Taiwan University**  
*Computer Vision · Edge-Aware Model Selection · Real-Time Optimization · Sparse Solvers · Embedded C++*

</div>

---

## Live Portfolio & Interactive Replays

This repository hosts the landing hub at **[ihave2brush.github.io](https://ihave2brush.github.io/)**, designed to match the visual system and bilingual (`EN / 繁體中文`) interface of my interactive project pages:

- **F1TENTH Real-Time Overtaking Planner** — [Interactive Replay](https://ihave2brush.github.io/f1tenth_benchmarks/) · [GitHub](https://github.com/Ihave2brush/f1tenth_benchmarks) · [ROS 2 Stack](https://github.com/weiks-solab/f1tenth)
- **Distance-Aware GraphSLAM** — [Interactive Replay](https://ihave2brush.github.io/fsae-graphslam-trust/) · [490 m Lap](https://ihave2brush.github.io/fsae-graphslam-trust/?case=circuit) · [GitHub](https://github.com/Ihave2brush/fsae-graphslam-trust)
- **Autonomous Drifting Control Benchmark** — [Interactive Replay](https://ihave2brush.github.io/autonomous-drifting-control/) · [Report PDF](https://ihave2brush.github.io/autonomous-drifting-control/Autonomous_Drifting_Final_Report.pdf) · [GitHub](https://github.com/Ihave2brush/autonomous-drifting-control)

---

## Featured Projects

### 1. NTU Racing (Formula SAE) — Monocular Cone Perception & Autonomous Systems
- Built a monocular camera + IMU + YOLO BEV pipeline feeding EKF SLAM (`67°` camera tilt decoupling, velocity `STD 6.18 → 2.03 m/s`) and Python/OpenCV labeling tools (`days → hours`).
- Scaled PoC to **11,572 FSOCO images** (team-grouped split) after auditing legacy `YOLO26n` (`0.48%` recall `<16 px`), lifting recall to **58.3%** with `960 px YOLO11n` (`2.4 ms` on RTX 5090); adopted `960 → 1280` inference upscaling (`+14.6%` small-cone hits for `+0.1 ms`), hyperbolic foveation trade-off study (`1,164` real-car frames), and `YOLO11n-Pose` keypoints to address `0.15 m` pinhole BEV ground-contact bias.
- Former **Team Captain (80 members, Jul 2024 – Sep 2025)** and earlier Electric System member (`C++/ImGui` live telemetry dashboard).

### 2. F1TENTH Real-Time Overtaking Planner — Performance Optimization & Verification
- Replaced `5 cm` coarse sampling (`16.6%` missed violations) with offline `5 mm` lookup grids + exact three-disc fallback, cutting collision-check median `~93%` (`43.2 → 2.8 ms`; `>99.6%` fewer exact checks).
- Combined shared reference caching, KD-tree, Numba JIT, disk caching (`1.1 → 0.03 s` load), and `gc.freeze()` (`83–87 ms` GC pauses removed) to cut full-step median **94.6%** (`89.4 → 4.8 ms`, `5 → 0` timeouts), verified at **100% parity** across 480 ROS 2 Humble rounds.

### 3. Distance-Aware GraphSLAM — Robust Estimation & Solver Benchmarking
- Formulated distance-aware GraphSLAM with closed-form reliability variables (`s_k ∈ [0, 1]`) analytically eliminated to preserve reduced problem size.
- Across `1,000` simulated graphs, reduced overall map RMSE **77.3%** vs. standard GraphSLAM (`66.6 → 15.1 cm`) and **95.0%** under repeated distant mismatches (`178.9 → 9.0 cm`).
- Implemented sparse CSR solvers with analytic Jacobians (`1.5×10⁻⁸` vs. finite differences); Gauss–Newton achieved `~18×` speedup over SLSQP and `2×` over LM.

### 4. AeroRider Autonomous Sail-Rover — Embedded C++ Firmware
- Architected modular ESP32/PlatformIO C++ firmware (`3-state FSM`, external `16-bit I²C ADS1115`, decoupled `MPU6050` register reads and dual-bus `AS5600` drivers with retry checks).
- Replaced unstable Power-Law wind calibration with `1.2 s` sliding-window filtering and compensated mechanical launch bias in firmware — sole team to hit the 100-point zone ([100-Pt Run Video](https://youtu.be/4Xs5WOjBomc)).

### 5. Autonomous Drifting Control — LQR, Linear MPC, RTI-SQP NMPC & PPO Benchmark
- Unified nonlinear single-track benchmark (`50 Hz` control / `500 Hz` RK4): NMPC achieved `86.4%` (`146/169`) initial-state recovery vs. PPO `75.1%`, while PPO recovered `5/6` friction levels with 6-frame observation history at `7.0 µs` desktop step time.
- Custom QP (`140×` vs. `quadprog`) and RTI-SQP NMPC (`159×` vs. `nlmpc`) solvers; shared forward predictor lifted `40 ms` delayed recovery from `18.2%` to `68.2%`.

---

© 2026 Kimi Hsu (許宸碩). Hosted on GitHub Pages.
