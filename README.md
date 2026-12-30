<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="Akshit Sharma, Robotics Software Engineer and Robotics &amp; AI Researcher">
</picture>

<p align="center">
  <a href="https://in.linkedin.com/in/akshit-2302"><b>LinkedIn</b></a> &nbsp;&nbsp;
  <a href="https://github.com/Akshit-Sh"><b>GitHub</b></a> &nbsp;&nbsp;
  <a href="#publications"><b>Research on Zenodo</b></a> &nbsp;&nbsp;
  <a href="https://orcid.org/0009-0002-5363-5758"><b>ORCID</b></a>
</p>

I work at the intersection of robotics, autonomous systems and artificial intelligence, with interests in multimodal perception, sensor fusion, navigation and reliable robotic systems.

## About

- **Now:** STEM Trainer in robotics, AI, drones and 3D printing (KV Teachers / IIT Delhi IHFC)
- **Research experience:** Research Intern, IIT Roorkee
- **Education:** B.Sc. (Hons.) Computer Science, University of Delhi (ARSD College), CGPA 8.176/10. MCA, IGNOU: academic requirements completed, final result awaited

**Research interests:** multimodal perception · RGB–LiDAR sensor fusion · SLAM and state estimation · autonomous navigation · multi-robot inspection and coordination · visual correspondence and computer vision · reliable embodied AI and uncertainty-aware perception

## Featured research

### RGB–LiDAR fusion for local occupancy estimation

<img src="assets/p1-fusion.svg" width="100%" alt="Camera and LiDAR features fused into an occupancy grid">

Feature-level fusion of an RGB camera and 2D LiDAR that predicts a local 20×20 occupancy grid and drives reactive obstacle avoidance in simulation. It uses 512-dimensional visual and 256-dimensional LiDAR features, sensor synchronisation and TF2 transforms.

| Precision | Recall | IoU |
| :---: | :---: | :---: |
| **0.910** | **0.890** | **0.818** |

<sub>Simulation results as reported in the preprint. The public repository is a reconstructed implementation and has not reproduced these values.</sub>

`ROS 2` `Gazebo` `RViz` `PyTorch` `TF2`

[**Preprint**](https://doi.org/10.5281/zenodo.22721365) &nbsp;·&nbsp; [**Code**](https://github.com/Akshit-Sh/rgb-lidar-fusion-predictive-perception)

### Three-robot inspection testbed

<img src="assets/p2-multirobot.svg" width="100%" alt="Three robots on separate waypoint routes">

Three TurtleBot3 Burger robots with independent namespaces and sensor streams, run by a centralised mission executor.

- A* navigation on a static world, LiDAR obstacle stop/resume and waypoint execution
- SLAM and occupancy mapping (partial map)
- Failure detection and task reassignment experiments
- Language-grounded task planning, evaluated separately from navigation

<sub>Simulation only. Full mission recovery after an injected robot failure has not been demonstrated.</sub>

`ROS 2 Humble` `Gazebo Classic` `TurtleBot3` `SLAM Toolbox` `A*`

[**Preprint**](https://doi.org/10.5281/zenodo.24089918) &nbsp;·&nbsp; [**Code**](https://github.com/Akshit-Sh/ltu-robotics-ai-phd-assignment)

### DeformableFusion

<img src="assets/p3-deformable.svg" width="100%" alt="Confidence-filtered correspondences on a deforming surface">

Which visual matches can be trusted when an object changes shape? This study combines frozen DINOv2 descriptors with mutual nearest-neighbour matching, confidence-based filtering and RANSAC geometric verification.

- 312 source-to-target frame pairs, including a held-out split
- Matching error, PCK@10, PCK@20 and correspondence coverage
- Bootstrap resampling and Wilcoxon tests with Holm correction

<sub>One deformable-object sequence; reference tracks are SIFT-derived, not manual ground truth.</sub>

`DINOv2` `PyTorch` `RANSAC`

[**Code and results**](https://github.com/Akshit-Sh/DeformableFusion)

### Long-term reliability in multi-robot inspection

<img src="assets/p4-reliability.svg" width="100%" alt="Evidence validity decay and four task dispositions">

A literature-based analysis of how sensor, robot, environment and communication degradation undermine task decisions, with a proposed evidence-aware coordination framework.

<sub>Research proposal: the framework is not yet implemented or experimentally validated.</sub>

[**Preprint**](https://doi.org/10.5281/zenodo.24445572)

## Publications

Preprints and research reports on Zenodo. **They are not peer-reviewed publications.**

1. **[Feature-Level Fusion of RGB Camera and 2-D LiDAR for Local Occupancy Estimation and Reactive Navigation: A Controlled Simulation Study](https://doi.org/10.5281/zenodo.22721365)**<br><sub>Preprint, September 2026</sub>
2. **[A Three-Robot Inspection Testbed in ROS 2 and Gazebo Classic: Static-World A\* Navigation and Separate Language-Grounded Task Planning](https://doi.org/10.5281/zenodo.24089918)**<br><sub>Preprint, November 2026</sub>
3. **[Long-Term Reliability in Multi-Robot Inspection: Deployment Challenges and Evidence-Aware Task Coordination](https://doi.org/10.5281/zenodo.24445572)**<br><sub>Preprint, November 2026</sub>

## Technical expertise

| Area | Tools and methods |
| :--- | :--- |
| **Robotics and middleware** | ROS 2 Humble, Gazebo Classic, TurtleBot3, TF2, RViz |
| **AI and computer vision** | PyTorch, DINOv2, computer vision, sensor fusion |
| **Simulation and research** | SLAM, A*, autonomous navigation; exploring MuJoCo and Isaac Lab |
| **Programming** | Python, C++, JavaScript, Java |
| **Software engineering** | React, Node.js, MongoDB, MySQL, Git, Linux |
| **Engineering** | MATLAB, Arduino, embedded control, PWM |

## Experience

**STEM Trainer: Robotics, AI, Drones and 3D Printing**<br>
KV Teachers / IIT Delhi (IHFC) · April 2026 – present

**Research Intern, Embedded Control**<br>
IIT Roorkee · April – May 2026<br>
Arduino-based closed-loop buck converter control, built and tested on hardware

**Atal Tinkering Lab Trainer**<br>
Cograd, at Jawahar Navodaya Vidyalaya · November 2025 – May 2026

**Computer Science / Informatics Practices Teacher**<br>
Himalayan Public School · April – September 2025

**Freelance Software Developer**<br>
January 2024 – present · React, Node.js, MongoDB and MySQL client websites

---

<p align="center">
Interested in research collaborations and opportunities in robotics, autonomous systems, multimodal perception and reliable AI.
<br><br>
<a href="https://in.linkedin.com/in/akshit-2302"><b>LinkedIn</b></a> &nbsp;&nbsp;
<a href="https://orcid.org/0009-0002-5363-5758"><b>Research record</b></a>
</p>
