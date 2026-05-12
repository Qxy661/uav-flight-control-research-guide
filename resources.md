# 无人机飞控科研资源大全

> 本文档收录了无人机飞控领域最全面的开源项目、论文、工具和学习资源。

---

## 目录

- [GitHub 高星项目](#github-高星项目)
  - [飞控固件](#飞控固件)
  - [路径规划](#路径规划)
  - [控制算法](#控制算法)
  - [仿真平台](#仿真平台)
  - [强化学习](#强化学习)
  - [ROS2集成](#ros2集成)
- [必读论文清单](#必读论文清单)
  - [控制算法](#控制算法论文)
  - [四旋翼动力学](#四旋翼动力学论文)
  - [路径规划](#路径规划论文)
  - [强化学习](#强化学习论文)
  - [视觉导航](#视觉导航论文)
- [学术工具](#学术工具)
  - [文献管理](#文献管理)
  - [写作工具](#写作工具)
  - [数据分析](#数据分析)
- [学习平台](#学习平台)
  - [在线课程](#在线课程)
  - [文档与教程](#文档与教程)
  - [社区论坛](#社区论坛)
- [GitHub 学习项目](#github-学习项目)
  - [论文阅读](#论文阅读)
  - [AI/ML学习路线](#aiml学习路线)
  - [学术写作](#学术写作)

---

## GitHub 高星项目

### 飞控固件

| 项目 | Stars | 语言 | 简介 | 链接 |
|------|-------|------|------|------|
| ArduPilot | 15.1k | C++ | 功能最全面的开源飞控，支持多旋翼/固定翼/地面车 | https://github.com/ArduPilot/ardupilot |
| PX4-Autopilot | 11.7k | C++ | 专业级飞控，ROS2原生集成，uORB中间件 | https://github.com/PX4/PX4-Autopilot |
| Avem | 2.8k | C | STM32轻量级飞控，代码简洁适合学习 | https://github.com/but0n/Avem |
| esp-drone | 1.8k | C | ESP32迷你无人机固件，适合STEM教育 | https://github.com/espressif/esp-drone |
| dRehmFlight | 1.4k | C++ | Arduino/Teensy飞控，极简入门 | https://github.com/nickrehm/dRehmFlight |
| betaflight | 11k | C | FPV竞速无人机飞控 | https://github.com/betaflight/betaflight |
| FMT-Firmware | 705 | C | Firmament飞控，中文社区活跃 | https://github.com/Firmament-Autopilot/FMT-Firmware |

### 路径规划

| 项目 | Stars | 机构 | 算法 | 链接 |
|------|-------|------|------|------|
| Fast-Planner | 3.3k | 港科大 | 运动学搜索+B样条优化 | https://github.com/HKUST-Aerial-Robotics/Fast-Planner |
| ego-planner | 2.5k | 浙大 | 无ESDF梯度规划，~1ms | https://github.com/ZJU-FAST-Lab/ego-planner |
| FUEL | 1.4k | 港科大 | 快速自主探索，3-8x加速 | https://github.com/HKUST-Aerial-Robotics/FUEL |
| GCOPTER | 1.2k | 浙大 | MINCO轨迹优化 | https://github.com/ZJU-FAST-Lab/GCOPTER |
| Faster | 1.2k | MIT | 安全轨迹规划，IROS 2019最佳论文入围 | https://github.com/mit-acl/faster |
| quadrotor | 1.1k | UPenn | 教学用：Dijkstra/A*/最小snap | https://github.com/yrlu/quadrotor |
| Teach-Repeat-Replan | 1.1k | 港科大 | 复杂环境激进飞行系统 | https://github.com/HKUST-Aerial-Robotics/Teach-Repeat-Replan |

### 控制算法

| 项目 | Stars | 算法 | 链接 |
|------|-------|------|------|
| safe-control-gym | 880 | PID/LQR/MPC/SAC/PPO + 安全滤波器 | https://github.com/learnsyslab/safe-control-gym |
| rpg_quadrotor_control | 710 | ETH四旋翼几何控制 | https://github.com/uzh-rpg/rpg_quadrotor_control |
| mavros_controllers | 504 | MAVROS几何控制器 | https://github.com/Jaeyoung-Lim/mavros_controllers |
| high_mpc | 543 | MPC策略搜索 | https://github.com/uzh-rpg/high_mpc |
| gymfc | 440 | RL飞控调参框架 | https://github.com/wil3/gymfc |
| neuroflight | 243 | ML/RL飞控固件 | https://github.com/wil3/neuroflight |

### 仿真平台

| 项目 | Stars | 特点 | 链接 |
|------|-------|------|------|
| XTDrone | 1.6k | 国内最流行，中文文档好，支持多机 | https://github.com/robin-shaun/XTDrone |
| GAAS | 2.1k | 全自主飞行系统，激光定位 | https://github.com/generalized-intelligence/GAAS |
| gym-pybullet-drones | 2k | PyBullet Gymnasium，RL环境 | https://github.com/learnsyslab/gym-pybullet-drones |
| rotors_simulator | 1.5k | ETH经典Gazebo仿真器 | https://github.com/ethz-asl/rotors_simulator |
| aerial-autonomy-stack | 426 | ROS2+PX4最新架构，2026 | https://github.com/JacopoPan/aerial-autonomy-stack |

### 强化学习

| 项目 | Stars | 特点 | 链接 |
|------|-------|------|------|
| gym-pybullet-drones | 2k | PyBullet Gym环境，兼容stable-baselines3 | https://github.com/learnsyslab/gym-pybullet-drones |
| safe-control-gym | 880 | PyBullet + CasADi，安全学习控制 | https://github.com/learnsyslab/safe-control-gym |
| AirsimDRL | 293 | AirSim视觉DRL避障 | https://github.com/sunghoonhong/AirsimDRL |
| vitfly | 201 | Vision Transformer端到端避障 | https://github.com/anish-bhattacharya/vitfly |

---

## 必读论文清单

### 控制算法论文

| # | 论文 | 年份 | 关键内容 | 推荐度 |
|---|------|------|---------|--------|
| 1 | Astrom & Hagglund, "PID Controllers: Theory, Design, and Tuning" | 1995 | PID经典教材，理论+实践 | ★★★★★ |
| 2 | 韩京清, "自抗扰控制技术" | 2008 | ADRC中文原创，理论+实践 | ★★★★★ |
| 3 | Bemporad & Di Marco, "Model Predictive Control" | 2002 | MPC入门经典 | ★★★★ |
| 4 | Slotine & Li, "Applied Nonlinear Control" | 1991 | 非线性控制基础 | ★★★★ |
| 5 | Khalil, "Nonlinear Systems" | 2002 | 非线性系统理论 | ★★★★ |

### 四旋翼动力学论文

| # | 论文 | 年份 | 关键内容 | 推荐度 |
|---|------|------|---------|--------|
| 1 | Pounds et al., "Modelling and Control of a Large Quadrotor Robot" | 2010 | 经典建模方法 | ★★★★★ |
| 2 | Mahony et al., "Multirotor Aerial Vehicles: Modeling, Estimation, and Control" | 2012 | 综述+控制 | ★★★★★ |
| 3 | Faessler et al., "Differential Flatness of Quadrotor Dynamics" | 2018 | 微分平坦理论 | ★★★★ |

### 路径规划论文

| # | 论文 | 年份 | 关键内容 | 推荐度 |
|---|------|------|---------|--------|
| 1 | Karaman & Frazzoli, "Sampling-based Algorithms for Optimal Motion Planning" | 2011 | RRT*经典 | ★★★★★ |
| 2 | Zhou et al., "Fast-Planner" | 2019 | 运动学搜索+B样条 | ★★★★★ |
| 3 | Wang et al., "Ego-Planner" | 2021 | 无ESDF梯度规划 | ★★★★★ |
| 4 | Geneva et al., "Online Trajectory Generation" | 2020 | B样条轨迹优化 | ★★★★ |
| 5 | Deits et al., "Aggressive Quadrotor Flight in Cluttered Environments" | 2015 | MIT经典 | ★★★★ |

### 强化学习论文

| # | 论文 | 年份 | 关键内容 | 推荐度 |
|---|------|------|---------|--------|
| 1 | Kaufmann et al., "Deep Drone Acrobatics" | 2019 | RL激进飞行 | ★★★★★ |
| 2 | Loquercio et al., "Learning High-Speed Flight in the Wild" | 2021 | 视觉RL高速飞行 | ★★★★★ |
| 3 | Bonnet et al., "Learning Agile and Dynamic Motor Skills for Legged Robots" | 2021 | 可迁移到无人机 | ★★★★ |
| 4 | Schulman et al., "Proximal Policy Optimization Algorithms" | 2017 | PPO算法，RL基础 | ★★★★★ |

### 视觉导航论文

| # | 论文 | 年份 | 关键内容 | 推荐度 |
|---|------|------|---------|--------|
| 1 | Mur-Artal et al., "ORB-SLAM" | 2015 | 视觉SLAM经典 | ★★★★★ |
| 2 | Qin et al., "VINS-Mono" | 2018 | 视觉惯性里程计 | ★★★★★ |
| 3 | Falanga et al., "Vision-Based Quadrotor Landing" | 2018 | 视觉降落 | ★★★★ |

---

## 学术工具

### 文献管理

| 工具 | 类型 | 特点 | 链接 |
|------|------|------|------|
| Zotero | 文献管理 | 免费开源，浏览器插件一键保存 | https://www.zotero.org |
| Mendeley | 文献管理 | Elsevier出品，PDF注释 | https://www.mendeley.com |
| Google Scholar | 文献检索 | 免费，覆盖广 | https://scholar.google.com |
| Semantic Scholar | AI文献发现 | AI推荐，影响力分析 | https://www.semanticscholar.org |
| Connected Papers | 论文图谱 | 可视化论文关系 | https://www.connectedpapers.com |
| Research Rabbit | 文献推荐 | AI发现相关论文 | https://www.researchrabbit.ai |
| Elicit | AI文献分析 | AI辅助文献综述 | https://elicit.com |

### 写作工具

| 工具 | 用途 | 链接 |
|------|------|------|
| Overleaf | 在线LaTeX编辑 | https://www.overleaf.com |
| Grammarly | 英文语法检查 | https://www.grammarly.com |
| QuillBot | 改写/润色 | https://www.quillbot.com |
| Writefull | 学术英语润色 | https://www.writefull.com |
| DeepL | 翻译 | https://www.deepl.com |
| Paperpal | 论文润色 | https://paperpal.com |

### 数据分析

| 工具 | 用途 |
|------|------|
| Python (NumPy/Pandas/Matplotlib/Seaborn) | 数据处理与可视化 |
| R/RStudio | 统计分析 |
| Origin | 科学绘图 |
| MATLAB | 数值计算 |

---

## 学习平台

### 在线课程

| 平台 | 课程 | 链接 |
|------|------|------|
| Coursera | Research Methods (U. London) | https://www.coursera.org |
| edX | Research Methods | https://www.edx.org |
| MIT OCW | Intro to Qualitative Research | https://ocw.mit.edu |
| 中国大学MOOC | 研究方法论 | https://www.icourse163.org |

### 文档与教程

| 资源 | 链接 |
|------|------|
| PX4 官方文档 | https://docs.px4.io |
| ArduPilot 文档 | https://ardupilot.org/dev |
| ROS2 官方教程 | https://docs.ros.org |
| Overleaf LaTeX教程 | https://www.overleaf.com/learn |
| Zotero 官方指南 | https://www.zotero.org/support/start |

### 社区论坛

| 社区 | 链接 |
|------|------|
| PX4 讨论区 | https://discuss.px4.io |
| ArduPilot 讨论区 | https://discuss.ardupilot.org |
| Dronecode | https://dronecode.org |
| Reddit r/UAV | https://reddit.com/r/UAV |

---

## GitHub 学习项目

### 论文阅读

| 项目 | Stars | 简介 | 链接 |
|------|-------|------|------|
| papers-we-love | 106k | CS经典论文社区 | https://github.com/papers-we-love/papers-we-love |
| mli/paper-reading | 33.2k | 李沐论文精读+B站视频 | https://github.com/mli/paper-reading |
| Deep-Learning-Papers-Reading-Roadmap | 39.5k | DL论文阅读路线图 | https://github.com/floodsung/Deep-Learning-Papers-Reading-Roadmap |
| awesome-deep-learning-papers | 26.1k | 高引DL论文列表 | https://github.com/terryum/awesome-deep-learning-papers |

### AI/ML学习路线

| 项目 | Stars | 简介 | 链接 |
|------|-------|------|------|
| generative-ai-for-beginners | 111k | 微软生成式AI入门 | https://github.com/microsoft/generative-ai-for-beginners |
| llm-course | 79.2k | LLM课程+路线图 | https://github.com/mlabonne/llm-course |
| Awesome-LLM | 26.8k | LLM资源大全 | https://github.com/Hannibal046/Awesome-LLM |
| d2l-zh | 77.8k | 动手学深度学习 | https://github.com/d2l-ai/d2l-zh |
| annotated_deep_learning | 66.6k | DL论文实现注释 | https://github.com/labmlai/annotated_deep_learning_paper_implementations |

### 学术写作

| 项目 | Stars | 简介 | 链接 |
|------|-------|------|------|
| Awesome-CV | 20k | LaTeX简历模板 | https://github.com/posquit0/Awesome-CV |
| thuthesis | 5.3k | 清华学位论文模板 | https://github.com/tuna/thuthesis |
| awesome-LaTeX | 4.7k | LaTeX资源大全 | https://github.com/egeerardyn/awesome-LaTeX |
| awesome-research | 2.6k | 科研工具集合 | https://github.com/emptymalei/awesome-research |
| the-turing-way | 2.1k | 可复现研究手册 | https://github.com/the-turing-way/the-turing-way |
| awesome-scientific-writing | 940 | 科学写作工具 | https://github.com/writing-resources/awesome-scientific-writing |

---

> 本资源列表持续更新中。如有遗漏或错误，请提交 Issue。
