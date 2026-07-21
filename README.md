# Carla-Dataset
A dataset created by Carla simulator for a zero-risk conditions in Spatiotemporal perception experiments



https://github.com/user-attachments/assets/44bf73ac-39c2-462e-8320-90788c7bf63f

## Technical Overview

Carla-Dataset is a synthetic multi-modal benchmark generated within the CARLA simulator to study Spatiotemporal Context Awareness for dynamic-agent collision avoidance. It is designed to evaluate how Artificial Cognition systems—and specifically Vision-Language Models (VLMs)—perceive, reason about, and predict the near-future trajectory of moving agents (vehicles, cyclists, pedestrians) in order to anticipate and avoid imminent collisions.

Rather than relying on real-world recordings, which inherently carry physical, ethical, and safety risks when capturing actual collision or near-collision events, this dataset reproduces controlled collision and non-collision scenarios entirely in simulation. This zero-risk approach allows systematic, repeatable testing of context-aware reasoning models under hazardous dynamics that would be unsafe or impossible to capture with real sensors and real agents.

The long-term goal of this line of research is to support context-aware navigation systems for assistive technologies (e.g., devices for the blind), mobile robots, and autonomous vehicles—agents that must interpret their surroundings and anticipate the motion of dynamic obstacles to avoid collisions in real environments.

**Current Status:** This repository contains a representative preview subset of the full dataset. The complete dataset—covering a substantially wider set of scenarios, agent types, and environmental conditions—is used internally for model training and evaluation, and is shared here in reduced form for reproducibility and safe public release.

---

## Dataset Structure & Sensing Modalities

Each recorded scene bundles multiple synchronized sensor streams captured from the ego-agent's perspective inside CARLA:

* **RGB:** Standard forward-facing camera frames for visual context.
* **Depth:** Per-pixel depth maps for spatial/geometric reasoning.
* **Semantic Segmentation:** Pixel-level scene understanding (road, agents, obstacles, etc.).
* **Optical Flow:** Frame-to-frame motion vectors to capture dynamic-agent movement.
* **DVS (Dynamic Vision Sensor):** Event-based data emulating asynchronous, high-temporal-resolution perception.
* **LiDAR:** Point cloud and top-down projections for 3D spatial awareness.

Scenes are organized by agent type and outcome (e.g., `car_collision`, `bicycle_noncollision`, `pedestrian_collision`), each paired with a `ground_truth.json` and `collision_log.json` describing the scenario's dynamics and outcome labels.

> **Notice for Evaluators and Users:** This preview subset is intentionally limited in size and diversity. It is intended to demonstrate data structure and modality alignment, not to serve as a complete training corpus.

---

## Key Features

* **Zero-Risk Data Generation:** Collision and near-collision dynamics are reproduced safely in simulation, avoiding any physical risk to people, vehicles, or hardware.
* **Multi-Modal Spatiotemporal Data:** Synchronized RGB, depth, semantic, optical flow, DVS, and LiDAR streams per scene.
* **Context-Aware Evaluation Target:** Built specifically to probe VLM reasoning about dynamic-agent trajectories and imminent collision risk.
* **Reproducibility-First Design:** Deterministic scenario generation in CARLA enables exact replication of experiments across research groups.

---

## Academic Context & Credits

This project is developed as part of a PhD research at the University of Messina.

* **Laboratory:** HuM-HI Lab (Human Machine Laboratory - Hybrid Intelligence)

* **Institution:** University of Messina (UniME), Italy
* **Supervisor:** Prof. Giancarlo Iannizzotto
* **Author:** Benyamin Senobari

---

## Getting Started (Preview Subset)

### Prerequisites
* Python 3.9 or higher
* CARLA Simulator (for regenerating or extending scenarios)
* OpenCV (`opencv-python`) for video/frame processing utilities

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/B-Senobari/Carla-Dataset.git
   cd Carla-Dataset
   ```
