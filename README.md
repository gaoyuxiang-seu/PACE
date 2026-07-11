<h1 align="center">
PACE: Passability and Memory Integrated Exploration for UAVs in Large-scale and Cluttered Environments
</h1>

<p align="center">
  <strong>IEEE Robotics and Automation Letters (RA-L),  2026</strong>
</p>

<p align="center">
  Yuxiang Gao,
  Zhuoxuan Wang,
  Xianlu Tao,
  Jinle Xu,
  Shuguo Pan,
  Wang Gao
</p>

<p align="center">
  <a href="https://ieeexplore.ieee.org/document/11600998">
    <img src="https://img.shields.io/badge/Paper-IEEE%20Xplore-00629B?logo=ieee&logoColor=white" alt="IEEE Xplore">
  </a>
  <a href="https://doi.org/10.1109/LRA.2026.3711825">
    <img src="https://img.shields.io/badge/DOI-10.1109%2FLRA.2026.3711825-blue" alt="DOI">
  </a>
  <a href="https://youtu.be/LaNS0w90B1s">
    <img src="https://img.shields.io/badge/Video-YouTube-FF0000?logo=youtube&logoColor=white" alt="YouTube">
  </a>
</p>

## 📝 Abstract

Autonomous exploration in large-scale and cluttered environments remains a severe challenge for unmanned aerial vehicles (UAVs). Existing methods still suffer from high computational costs, long-distance revisits, and discontinuous flight.

To address these issues, we propose **PACE**, a hierarchical exploration framework designed for high-speed flight in large-scale and cluttered environments. First, we introduce a passability-based frontier classification mechanism to distinguish potential channels from local dead-ends, providing essential priors for decision-making. On this basis, a memory-guided global planner is proposed, which maintains the consistency of long-term global intent with low computation cost through an adaptive sliding window and anchor point constraints. Furthermore, it employs an adaptive priority adjustment method to adjust the global order more reasonably in scenarios of various scales to avoid future revisits. Finally, an intent-aware local planner is proposed to achieve agile and fluid flight by switching between traverse and link modes, tightly integrating global guidance with local maneuvers.

Extensive simulation experiments demonstrate that the proposed method significantly outperforms state-of-the-art methods in flight velocity and exploration efficiency. Real-world experiments further validate the value of the proposed method in practical applications.

## 🖼️ Framework

<p align="center">
  <img src="figures/frame.png" width="60%" alt="Overview of the PACE framework">
</p>

<p align="center">
  <sub><b>Fig. 1.</b> Overview of the proposed framework.</sub>
</p>

<br>

<p align="center">
  <img src="figures/FIS-P.png" width="50%" alt="Passability-aware frontier cluster classification">
</p>

<p align="center">
  <sub><b>Fig. 2.</b> Frontier cluster classification based on UAV diameter and safe distance. Passable clusters (red arrows) reveal potential frontiers (red dashed boxes), while impassable ones (blue arrows) indicate dead-ends.</sub>
</p>

<br>

<p align="center">
  <img src="figures/Mem.png" width="50%" alt="Memory-guided global planning">
</p>

<p align="center">
  <sub><b>Fig. 3.</b> Comparison of (b) myopic local planning and (c) memory-guided planning, with (a) as the global reference. (b) deviates from global intent due to myopia. In (c), local viewpoints are matched to the guide sequence (red dashed circles), and the anchor point (purple star) is locked. Filtering posterior dormant points (green diamonds) and solving constrained ATSP for active points (triangles) yields a path (blue) consistent with global guidance.</sub>
</p>

<br>

<p align="center">
  <img src="figures/intent-local.png" width="50%" alt="Intent-aware local planning">
</p>

<p align="center">
  <sub><b>Fig. 4.</b> Intent-aware strategies. (a) Traverse mode targets an aggressive goal (red triangle) for high-speed penetration while maintaining viewpoint attraction. (b) Link mode terminates at the viewpoint and utilizes the backup trajectory to seamlessly connect to the next global goal.</sub>
</p>

## 📄 Paper

Our paper is available on IEEE Xplore as an Early Access article:

<p align="center">
  <a href="https://ieeexplore.ieee.org/document/11600998">
    <strong>PACE: Passability and Memory Integrated Exploration for UAVs in Large-scale and Cluttered Environments</strong>
  </a>
</p>

<p align="center">
  IEEE Robotics and Automation Letters, 2026
</p>

<p align="center">
  <a href="https://ieeexplore.ieee.org/document/11600998">IEEE Xplore</a>
  &nbsp;|&nbsp;
  <a href="https://doi.org/10.1109/LRA.2026.3711825">DOI</a>
</p>

## 🎬 Demonstration Video

<p align="center">
  <a href="https://youtu.be/LaNS0w90B1s">
    <img src="https://img.youtube.com/vi/LaNS0w90B1s/maxresdefault.jpg"
         width="85%"
         alt="PACE simulation and real-world demonstration video">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/LaNS0w90B1s">
    <strong>Click here to watch the simulation and real-world demonstration</strong>
  </a>
</p>

## 💻 Source Code

We plan to open-source the code and related resources in the second half of 2026.

## ✒️ Citation

If you find this work useful, please cite our paper:

```bibtex
@ARTICLE{11600998,
  author  = {Gao, Yuxiang and Wang, Zhuoxuan and Tao, Xianlu and Xu, Jinle and Pan, Shuguo and Gao, Wang},
  journal = {IEEE Robotics and Automation Letters},
  title   = {{PACE}: Passability and Memory Integrated Exploration for {UAVs} in Large-scale and Cluttered Environments},
  year    = {2026},
  pages   = {1--8},
  doi     = {10.1109/LRA.2026.3711825}
}
```

## 🙏 Acknowledgements

We gratefully acknowledge the authors of the following open-source projects:

* [FUEL](https://github.com/HKUST-Aerial-Robotics/FUEL)
* [MARSIM](https://github.com/hku-mars/MARSIM)
* [SUPER](https://github.com/hku-mars/SUPER)
* [FAST-LIO2](https://github.com/hku-mars/FAST_LIO)
* [GCOPTER](https://github.com/ZJU-FAST-Lab/GCOPTER)
* [LBFGS-Lite](https://github.com/ZJU-FAST-Lab/LBFGS-Lite)
