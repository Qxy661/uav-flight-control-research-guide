# 🚁 无人机飞控科研入门到精通 — 保姆级指南

[![GitHub stars](https://img.shields.io/github/stars/Qxy661/uav-flight-control-research-guide?style=social)](https://github.com/Qxy661/uav-flight-control-research-guide)
[![GitHub forks](https://img.shields.io/github/forks/Qxy661/uav-flight-control-research-guide?style=social)](https://github.com/Qxy661/uav-flight-control-research-guide)
[![GitHub issues](https://img.shields.io/github/issues/Qxy661/uav-flight-control-research-guide)](https://github.com/Qxy661/uav-flight-control-research-guide/issues)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **面向人群**：大二/大三无人机飞控自动化方向本科生，对科研零基础但想入门的同学
> **目标**：从"不知道科研是什么"到"能独立完成一篇学术论文并投稿发表"
> **特色**：不是泛泛而谈的方法论，而是结合**无人机飞控领域**的实操指南

---

## 📋 目录

- [第一部分：认知重构 — 科研到底是什么](#第一部分认知重构--科研到底是什么)
  - [1.1 本科生为什么要接触科研](#11-本科生为什么要接触科研)
  - [1.2 科研 ≠ 做实验 ≠ 写论文](#12-科研--做实验--写论文)
  - [1.3 科研的本质：提出问题 → 解决问题 → 表达成果](#13-科研的本质提出问题--解决问题--表达成果)
  - [1.4 本科生科研 vs 研究生/博士科研](#14-本科生科研-vs-研究生博士科研)
  - [1.5 无人机飞控领域的科研地图](#15-无人机飞控领域的科研地图)
- [第二部分：论文阅读 — 科研的第一课](#第二部分论文阅读--科研的第一课)
  - [2.1 为什么要先学会读论文](#21-为什么要先学会读论文)
  - [2.2 论文的结构解剖](#22-论文的结构解剖)
  - [2.3 精读法：逐段拆解一篇论文](#23-精读法逐段拆解一篇论文)
  - [2.4 泛读法：一天读10篇论文的技巧](#24-泛读法一天读10篇论文的技巧)
  - [2.5 如何做论文笔记](#25-如何做论文笔记)
  - [2.6 论文阅读路线图（无人机飞控方向）](#26-论文阅读路线图无人机飞控方向)
- [第三部分：文献管理与综述](#第三部分文献管理与综述)
  - [3.1 文献管理工具：Zotero 从入门到精通](#31-文献管理工具zotero-从入门到精通)
  - [3.2 文献检索：找到你需要的论文](#32-文献检索找到你需要的论文)
  - [3.3 文献综述怎么写](#33-文献综述怎么写)
  - [3.4 如何用 Connected Papers 发现论文脉络](#34-如何用-connected-papers-发现论文脉络)
- [第四部分：找到你的研究问题](#第四部分找到你的研究问题)
  - [4.1 什么是"好的研究问题"](#41-什么是好的研究问题)
  - [4.2 从现有论文中挖掘问题的5种方法](#42-从现有论文中挖掘问题的5种方法)
  - [4.3 无人机飞控领域的热门研究方向（2024-2026）](#43-无人机飞控领域的热门研究方向2024-2026)
  - [4.4 本科生如何选择合适的课题](#44-本科生如何选择合适的课题)
- [第五部分：研究方法论](#第五部分研究方法论)
  - [5.1 对比实验法：最常用的科研范式](#51-对比实验法最常用的科研范式)
  - [5.2 消融实验：证明你的创新点](#52-消融实验证明你的创新点)
  - [5.3 仿真验证 vs 实物验证](#53-仿真验证-vs-实物验证)
  - [5.4 如何设计一个严谨的实验](#54-如何设计一个严谨的实验)
  - [5.5 数据分析与可视化](#55-数据分析与可视化)
- [第六部分：无人机飞控实验环境搭建](#第六部分无人机飞控实验环境搭建)
  - [6.1 开发环境配置](#61-开发环境配置)
  - [6.2 PX4 SITL 仿真环境](#62-px4-sitl-仿真环境)
  - [6.3 ArduPilot 仿真环境](#63-ardupilot-仿真环境)
  - [6.4 ROS2 + Gazebo 联合仿真](#64-ros2--gazebo-联合仿真)
  - [6.5 MATLAB/Simulink 仿真](#65-matlabsimulink-仿真)
  - [6.6 实物飞行平台搭建](#66-实物飞行平台搭建)
- [第七部分：论文写作 — 从零到发表](#第七部分论文写作--从零到发表)
  - [7.1 论文写作的总体思路](#71-论文写作的总体思路)
  - [7.2 各部分写作技巧](#72-各部分写作技巧)
  - [7.3 LaTeX 论文写作入门](#73-latex-论文写作入门)
  - [7.4 英文学术写作规范](#74-英文学术写作规范)
  - [7.5 如何画出高水平的论文图表](#75-如何画出高水平的论文图表)
  - [7.6 论文写作模板与示例](#76-论文写作模板与示例)
- [第八部分：投稿与发表](#第八部分投稿与发表)
  - [8.1 论文投稿流程](#81-论文投稿流程)
  - [8.2 期刊 vs 会议：如何选择](#82-期刊-vs-会议如何选择)
  - [8.3 无人机飞控领域的目标期刊和会议](#83-无人机飞控领域的目标期刊和会议)
  - [8.4 审稿意见回复](#84-审稿意见回复)
  - [8.5 本科生如何发表第一篇论文](#85-本科生如何发表第一篇论文)
- [第九部分：科研工具链大全](#第九部分科研工具链大全)
  - [9.1 文献工具](#91-文献工具)
  - [9.2 写作工具](#92-写作工具)
  - [9.3 实验工具](#93-实验工具)
  - [9.4 数据分析工具](#94-数据分析工具)
  - [9.5 项目管理工具](#95-项目管理工具)
  - [9.6 AI 辅助科研工具](#96-ai-辅助科研工具)
- [第十部分：无人机飞控领域深度资源](#第十部分无人机飞控领域深度资源)
  - [10.1 开源飞控项目](#101-开源飞控项目)
  - [10.2 路径规划与轨迹优化](#102-路径规划与轨迹优化)
  - [10.3 控制算法实现](#103-控制算法实现)
  - [10.4 仿真平台对比](#104-仿真平台对比)
  - [10.5 必读论文清单](#105-必读论文清单)
  - [10.6 GitHub 高星项目导航](#106-github-高星项目导航)
- [第十一部分：成长路线图](#第十一部分成长路线图)
  - [11.1 大二下学期：打基础阶段](#111-大二下学期打基础阶段)
  - [11.2 大三上学期：科研启动阶段](#112-大三上学期科研启动阶段)
  - [11.3 大三下学期：成果产出阶段](#113-大三下学期成果产出阶段)
  - [11.4 大四：发表与升学](#114-大四发表与升学)
- [第十二部分：科研心态与时间管理](#第十二部分科研心态与时间管理)
  - [12.1 本科科研的常见心态问题](#121-本科科研的常见心态问题)
  - [12.2 科研时间管理](#122-科研时间管理)
  - [12.3 避免常见坑](#123-避免常见坑)
- [第十三部分：如何找导师与加入课题组](#第十三部分如何找导师与加入课题组)
  - [13.1 为什么要找导师](#131-为什么要找导师)
  - [13.2 如何找到合适的导师](#132-如何找到合适的导师)
  - [13.3 加入课题组后的注意事项](#133-加入课题组后的注意事项)
- [第十四部分：实战案例 — 从零复现一篇论文](#第十四部分实战案例--从零复现一篇论文)
  - [14.1 为什么从复现开始](#141-为什么从复现开始)
  - [14.2 复现论文的完整流程](#142-复现论文的完整流程)
  - [14.3 案例：复现 Ego-Planner 路径规划](#143-案例复现-ego-planner-路径规划)
- [附录A：高频术语表](#附录a高频术语表)
- [附录B：常见问题解答](#附录b常见问题解答)
- [附录C：资源汇总表](#附录c资源汇总表)

---

## 🗺️ 如何使用这份指南

**三种阅读路径，按你的情况选择：**

**路径A：完全零基础（没读过论文，没搭过仿真）**
```
第一部分（认知） → 第二部分（读论文） → 第九部分（工具链） → 
第六部分（搭环境） → 第十四部分（复现实战） → 后续按需
```

**路径B：有编程基础但没科研经验**
```
第一部分（认知） → 第二部分（读论文） → 第四部分（找问题） → 
第六部分（搭环境） → 第五部分（方法论） → 第七部分（写作）
```

**路径C：已搭好环境，想快速出成果**
```
第四部分（找问题） → 第五部分（方法论） → 第六部分（实验） → 
第七部分（写作） → 第八部分（投稿）
```

---

## 🔭 科研全景图

```
你的科研之旅
═══════════════════════════════════════════════════════════════════

  【入门期】          【成长期】           【收获期】
   大二下              大三                大四
     │                  │                   │
     ▼                  ▼                   ▼
  ┌──────┐          ┌──────┐           ┌──────┐
  │ 搭环境 │ ──────▶ │ 做研究 │ ───────▶ │ 发论文 │
  │ 读论文 │         │ 写代码 │          │ 投稿  │
  │ 找导师 │         │ 做实验 │          │ 保研  │
  └──────┘          └──────┘           └──────┘
     │                  │                   │
     ▼                  ▼                   ▼
  ┌──────┐          ┌──────┐           ┌──────┐
  │ 每周  │          │ 每周  │           │ 每周  │
  │ 5-10h │         │15-25h│           │ 20h+ │
  └──────┘          └──────┘           └──────┘

═══════════════════════════════════════════════════════════════════

核心技能树
───────────────────────────────────────────────────────────────────

  📖 论文阅读          💻 编程实现           🔬 实验设计
  ├─ 精读/泛读         ├─ Python/C++         ├─ 对比实验
  ├─ 做笔记           ├─ ROS2/PX4           ├─ 消融实验
  └─ 文献综述          └─ MATLAB/Simulink     └─ 数据分析

  ✍️ 论文写作          🎯 问题发现           🤝 学术交流
  ├─ LaTeX            ├─ 文献调研            ├─ 组会报告
  ├─ 英文学术写作      ├─ 现有方法不足        ├─ 学术会议
  └─ 图表制作          └─ 跨领域借鉴          └─ 论文投稿

═══════════════════════════════════════════════════════════════════
```

---

## 🚀 第一周行动清单（立即开始）

> 如果你读完这份指南不知道从哪里开始，照着这个清单做就对了。

| 天 | 任务 | 产出 | 耗时 |
|----|------|------|------|
| **Day 1** | 安装Ubuntu/WSL2 + ROS2 Humble | 系统环境就绪 | 3h |
| **Day 2** | 克隆PX4代码，编译SITL，运行第一次仿真 | 看到Gazebo中的四旋翼 | 2h |
| **Day 3** | 用Zotero保存5篇论文，安装浏览器插件 | Zotero论文库建立 | 1h |
| **Day 4** | 精读第1篇论文（用三遍法），做笔记 | 第一篇精读笔记 | 2h |
| **Day 5** | 在PX4上修改PID参数，观察响应曲线变化 | PID调参实验记录 | 2h |
| **Day 6** | 精读第2篇论文，泛读3篇 | 5篇论文阅读记录 | 2h |
| **Day 7** | 和导师/学长面谈，确认研究方向 | 明确下一步计划 | 1h |

**完成后你将拥有：**
- 一个可运行的PX4仿真环境
- 一个包含5篇论文的Zotero库
- 2篇精读笔记 + 3篇泛读记录
- 一个明确的研究方向

---

## 第一部分：认知重构 — 科研到底是什么

### 1.1 本科生为什么要接触科研

很多人觉得"科研是研究生才做的事"，这是一个巨大的认知误区。

**本科生接触科研的三个核心收益：**

1. **保研/考研加分**：发表论文是保研面试和考研复试中最有说服力的加分项之一。一篇EI会议论文甚至一篇中文核心期刊论文，都可能成为你保研的关键筹码。

2. **深度理解专业知识**：课堂上学PID控制、学自动控制原理，只是背公式。但当你在PX4上实际调试PID参数，观察无人机的响应曲线，发现理论和实际的差异——这才是真正的理解。

3. **明确职业方向**：科研过程中你会接触到工业界和学术界的差异，帮助你决定是读研读博还是直接工作，是去大疆还是去研究所。

> **关键认知**：科研不是天才的专利，它是一项**可以学习的技能**。就像学编程一样，只要方法正确、持续练习，任何人都能掌握。

### 1.2 科研 ≠ 做实验 ≠ 写论文

很多人对科研有误解，以为科研就是：
- "在实验室里做实验" → 这叫**实验工作**
- "写一篇论文发出去" → 这叫**学术发表**
- "看很多论文" → 这叫**文献调研**

**完整的科研流程是：**

```
发现问题 → 文献调研 → 提出假设 → 设计实验 → 实现算法 → 
运行实验 → 分析数据 → 撰写论文 → 投稿发表 → 回复审稿
```

每一个环节都需要专门的技能。这份指南会逐一讲解。

### 1.3 科研的本质：提出问题 → 解决问题 → 表达成果

用一句话概括科研：**找到一个别人没解决（或没解决好）的问题，想出一个办法解决它，然后让别人知道你解决了。**

三个环节分别对应三种能力：

| 环节 | 核心能力 | 常见误区 |
|------|---------|---------|
| 提出问题 | 文献阅读能力、问题发现能力 | "我想做一个很酷的东西"（没有实际问题驱动） |
| 解决问题 | 算法设计、编程实现、实验验证 | "我的方法效果最好"（没有对比实验） |
| 表达成果 | 论文写作、图表制作、演讲汇报 | "我做完了写出来就行"（写作质量决定能否被接收） |

### 1.4 本科生科研 vs 研究生/博士科研

| 维度 | 本科生科研 | 研究生/博士科研 |
|------|-----------|---------------|
| **目标** | 学习科研方法，产出初步成果 | 推进学科前沿，产出高水平成果 |
| **时间** | 6-12个月 | 3-5年 |
| **深度** | 复现+改进已有方法 | 开创新方法/新理论 |
| **产出** | 会议论文/中文期刊/专利 | SCI期刊/顶会/博士论文 |
| **导师关系** | 主动找老师，老师给方向 | 课题组统一安排 |
| **推荐策略** | 从**复现**开始，不要上来就想创新 | 需要有原创性贡献 |

> **给大二同学的建议**：不要急着"创新"。先花3-6个月学会读论文、搭环境、复现别人的工作。当你能把一篇论文的方法完整复现出来，并且理解每一步为什么这么做的时候，你自然就能找到改进点。

### 1.5 无人机飞控领域的科研地图

无人机飞控领域的研究可以分为以下几个层次：

```
┌─────────────────────────────────────────────────────────┐
│                    应用层（Application）                   │
│   编队飞行 | 航拍优化 | 物流配送 | 农业植保 | 应急救援      │
├─────────────────────────────────────────────────────────┤
│                    规划层（Planning）                      │
│   路径规划 | 轨迹优化 | 避障策略 | 任务分配 | 群体智能       │
├─────────────────────────────────────────────────────────┤
│                    感知层（Perception）                    │
│   视觉SLAM | 深度估计 | 目标检测 | 传感器融合 | 定位导航    │
├─────────────────────────────────────────────────────────┤
│                    决策层（Decision）                      │
│   强化学习 | 自适应控制 | 故障诊断 | 安全机制 | LLM决策     │
├─────────────────────────────────────────────────────────┤
│                    控制层（Control）                       │
│   PID | ADRC | MPC | 滑模控制 | H∞ | LQR | 自抗扰        │
├─────────────────────────────────────────────────────────┤
│                    动力学层（Dynamics）                    │
│   建模 | 辨识 | 扰动分析 | 气动特性 | 电机模型              │
├─────────────────────────────────────────────────────────┤
│                    硬件层（Hardware）                      │
│   飞控板 | 传感器 | 电机电调 | 通信链路 | 电源管理           │
└─────────────────────────────────────────────────────────┘
```

**本科生推荐切入点：**
- 控制层（PID/ADRC）：最容易上手，代码资料丰富
- 规划层（路径规划）：有大量开源代码可复现
- 仿真验证：不需要硬件，纯软件就能做

> **📌 本章自查清单**
> - [ ] 我能用自己的话解释"科研是什么"
> - [ ] 我了解无人机飞控的7层技术栈
> - [ ] 我确定了自己感兴趣的切入层（控制/规划/仿真）
> - [ ] 我理解了"从复现开始"的策略
>
> **下一步**：进入第二部分，学习如何读论文 → [第二部分](#第二部分论文阅读--科研的第一课)

---

## 第二部分：论文阅读 — 科研的第一课

### 2.1 为什么要先学会读论文

> "科研的第一步不是做实验，而是读论文。"

论文是科研成果的**唯一正式载体**。你所有的创新、实验、方法，最终都要通过论文来呈现。而读论文是理解前人工作的最高效方式。

**读论文的目标：**
- 了解领域现状：谁做了什么，做到什么程度了
- 学习方法思路：别人怎么想的，怎么设计实验的
- 发现研究空白：还有什么没做好的，我能做什么
- 学习写作技巧：好的论文是怎么组织内容的

### 2.2 论文的结构解剖

一篇标准的学术论文（以IEEE格式为例）包含以下部分：

```
┌──────────────────────────────────────────┐
│  Title（标题）                              │
│  Abstract（摘要）                           │
│  Keywords（关键词）                         │
├──────────────────────────────────────────┤
│  1. Introduction（引言）                    │
│     - 背景介绍                              │
│     - 现有方法的问题                         │
│     - 本文的贡献                            │
│     - 论文组织结构                           │
├──────────────────────────────────────────┤
│  2. Related Work（相关工作）                 │
│     - 现有方法分类                           │
│     - 各方法优缺点                           │
│     - 本文与现有方法的区别                    │
├──────────────────────────────────────────┤
│  3. Method（方法）                          │
│     - 问题定义                              │
│     - 算法框架                              │
│     - 数学推导                              │
│     - 实现细节                              │
├──────────────────────────────────────────┤
│  4. Experiments（实验）                     │
│     - 实验设置（数据集、参数、硬件）            │
│     - 对比方法                              │
│     - 评价指标                              │
│     - 实验结果                              │
│     - 消融实验                              │
├──────────────────────────────────────────┤
│  5. Conclusion（结论）                      │
│     - 总结贡献                              │
│     - 局限性                               │
│     - 未来工作                              │
├──────────────────────────────────────────┤
│  References（参考文献）                      │
├──────────────────────────────────────────┤
│  Appendix（附录，可选）                      │
└──────────────────────────────────────────┘
```

### 2.3 精读法：逐段拆解一篇论文

**精读一篇论文的标准流程（约2-3小时）：**

**第一遍：快速浏览（15分钟）**
1. 读标题 → 这篇论文研究什么？
2. 读摘要 → 用了什么方法？效果如何？
3. 看图表 → 找到关键的算法框架图和实验结果图
4. 看结论 → 作者自己认为的贡献和局限

**第二遍：理解全文（1-2小时）**
1. 读引言 → 理解研究动机：为什么要研究这个问题？
2. 读方法 → 理解算法流程：怎么解决这个问题的？
3. 读实验 → 理解验证过程：怎么证明方法有效？
4. 标记不懂的公式和概念

**第三遍：批判性阅读（1小时）**
1. 这个方法的假设合理吗？
2. 实验对比是否公平？
3. 有没有没讨论的局限性？
4. 如果是我，会怎么改进？

**精读笔记模板：**
```markdown
# 论文精读笔记

## 基本信息
- 标题：
- 作者：
- 发表于：
- 链接：

## 一句话总结
这篇论文做了什么，用了什么方法，效果如何。

## 研究动机
为什么要做这个研究？现有方法有什么问题？

## 核心方法
用你自己的话描述算法流程。

## 关键实验
实验设置是什么？和哪些方法做了对比？主要结论是什么？

## 优点
1. 
2. 

## 局限与不足
1. 
2. 

## 对我的启发
1. 
2. 
```

### 2.4 泛读法：一天读10篇论文的技巧

泛读的目的不是理解每一篇论文的细节，而是**快速建立领域认知**。

**泛读流程（每篇15-30分钟）：**
1. 读标题和摘要（5分钟）
2. 看所有图表（5分钟）—— 图表是论文的精华
3. 读Introduction的最后一段——通常是贡献列表
4. 读Conclusion
5. 记录关键信息到表格中

**泛读记录表格：**
| 论文 | 年份 | 问题 | 方法 | 数据集 | 主要指标 | 代码 | 备注 |
|------|------|------|------|--------|---------|------|------|
| | | | | | | | |

### 2.5 如何做论文笔记

**推荐的笔记体系：**

1. **Zotero 笔记**：每篇论文在Zotero中做结构化笔记
2. **Obsidian/Notion 知识库**：按主题组织，建立论文之间的关联
3. **思维导图**：用XMind/MindMaster画领域全景图

**Obsidian 笔记示例结构：**
```
科研笔记/
├── 论文笔记/
│   ├── 2024_PID_Tuning_UAV.md
│   ├── 2024_ADRC_Quadrotor.md
│   └── ...
├── 领域地图/
│   ├── 无人机控制算法演进.md
│   └── 路径规划方法分类.md
├── 实验记录/
│   ├── PX4_PID实验_01.md
│   └── ...
└── 写作草稿/
    └── ...
```

### 2.6 论文阅读路线图（无人机飞控方向）

**阶段一：基础储备（第1-2周）**

先补必要的基础知识：
- 自动控制原理：PID控制、状态空间、稳定性分析
- 线性代数与矩阵论：矩阵运算、特征值、SVD
- 概率论与随机过程：卡尔曼滤波基础
- 编程基础：C/C++（飞控代码）、Python（数据分析）、MATLAB（仿真）

**阶段二：经典论文精读（第3-6周）**

按主题精读以下经典论文：

| 主题 | 必读论文 | 原因 |
|------|---------|------|
| PID控制 | Åström & Hägglund, "PID Controllers" (经典教材) | 理解PID的数学本质 |
| ADRC | 韩京清, "从PID到自抗扰控制技术" | ADRC的中文原创 |
| MPC | Rawlings et al., "Model Predictive Control" (教材) | MPC理论基础 |
| 四旋翼建模 | Pounds et al., "Modelling and Control of a Large Quadrotor Robot" | 经典建模方法 |
| 视觉SLAM | Mur-Artal et al., "ORB-SLAM" | 视觉导航基础 |
| 路径规划 | Karaman & Frazzoli, "Sampling-based algorithms for optimal motion planning" | RRT*经典 |

**阶段三：前沿追踪（持续进行）**

- 每周浏览IEEE T-RO、RA-L、ICRA、IROS的最新论文
- 关注arXiv的 `eess.SY`（系统与控制）和 `cs.RO`（机器人学）
- 跟踪GitHub上HKUST-Aerial-Robotics、ZJU-FAST-Lab等团队的最新开源

> **📌 本章自查清单**
> - [ ] 我能用三遍法精读一篇论文（15分钟浏览→理解全文→批判阅读）
> - [ ] 我有至少1篇论文的精读笔记（用了模板）
> - [ ] 我能用泛读法快速扫描10篇论文并记录关键信息
> - [ ] 我知道无人机飞控方向的必读论文清单
> - [ ] 我在Zotero中建立了论文库
>
> **下一步**：学习文献管理和综述写作 → [第三部分](#第三部分文献管理与综述)

---

## 第三部分：文献管理与综述

### 3.1 文献管理工具：Zotero 从入门到精通

**Zotero 是什么？** 免费开源的文献管理软件，能帮你收集、组织、引用和分享研究资料。

**安装与配置：**
1. 下载安装 Zotero 6+: https://www.zotero.org
2. 安装浏览器插件 Zotero Connector（Chrome/Firefox）
3. 安装 Word/LibreOffice 插件
4. 注册 Zotero 账号（用于同步）

**核心使用流程：**

```
发现论文 → 一键保存到Zotero → 自动抓取元数据 → 
分类整理 → 添加标签/笔记 → 写作时一键插入引用
```

**Zotero 高效技巧：**
- 用**集合（Collection）**按项目/主题分类
- 用**标签（Tag）**做细粒度标注（如 #PID #实验 #综述）
- 用**笔记（Note）**做论文阅读记录
- 用**关联（Related）**建立论文之间的链接
- 用 **Zotero Storage** 或 WebDAV 同步PDF

### 3.2 文献检索：找到你需要的论文

**检索工具优先级排序：**

| 工具 | 特点 | 适用场景 |
|------|------|---------|
| **Google Scholar** | 免费、覆盖广、引用分析 | 日常文献检索首选 |
| **Semantic Scholar** | AI推荐、影响力分析 | 发现相关论文 |
| **IEEE Xplore** | 工程领域权威 | 无人机/控制领域论文 |
| **Scopus** | 大型摘要数据库 | 综合检索 |
| **Web of Science** | 引文索引 | 追踪引用关系 |
| **CNKI（知网）** | 中文文献 | 中文期刊/学位论文 |
| **arXiv** | 预印本 | 最新研究（未正式发表） |
| **DBLP** | 计算机科学 | CS顶会/顶刊论文 |

**高效检索策略：**
- 用**引号**精确匹配：`"UAV flight control"`
- 用 `survey` 或 `review` 找综述：`"UAV" survey 2024`
- 用 `site:arxiv.org` 限定来源
- 查看高引论文的**引用列表**和**被引论文**，扩展阅读

### 3.3 文献综述怎么写

文献综述（Literature Review）不是简单地罗列"张三做了A，李四做了B"，而是要**有逻辑地组织和评价**现有工作。

**文献综述的组织方式：**

1. **按时间线**：展示方法的演进历程
2. **按方法类型**：将现有方法分类比较
3. **按问题**：围绕你要解决的问题组织
4. **按应用场景**：不同应用场景下的方法差异

**文献综述的标准结构：**
```
2.1 控制算法
  2.1.1 PID控制
  2.1.2 自抗扰控制（ADRC）
  2.1.3 模型预测控制（MPC）
2.2 路径规划
  2.2.1 基于搜索的方法
  2.2.2 基于采样的方法
  2.2.3 基于优化的方法
2.3 本文方法的定位
```

**写作要点：**
- 每段先概括，再展开细节
- 始终围绕"现有方法有什么不足，我怎么解决"这个逻辑
- 引用要新（近3-5年为主），也要有经典文献

**文献综述实战示例（四旋翼抗风扰控制）：**

```markdown
## 2.1 四旋翼飞行控制方法

### 2.1.1 PID控制
PID控制是四旋翼最常用的控制方法。PX4和ArduPilot等开源飞控
均采用级联PID架构[1]。然而，PID在面对外部风扰时，参数整定困难，
难以同时保证快速响应和抗扰性能[2]。

### 2.1.2 自抗扰控制（ADRC）
ADRC由韩京清提出[3]，通过扩张状态观测器（ESO）估计并补偿总扰动。
近年来，ADRC在无人机控制中受到广泛关注[4]。与PID相比，ADRC
不需要精确的系统模型，但带宽整定（w0和wc）仍需要经验[5]。

### 2.1.3 模型预测控制（MPC）
MPC通过在线优化求解控制输入，能显式处理约束[6]。然而，
MPC的计算开销较大，在嵌入式平台上实时性受限[7]。

### 2.1.4 强化学习方法
近年来，基于深度强化学习的无人机控制成为研究热点[8]。
然而，RL方法的安全性和可解释性仍是开放问题[9]。

## 2.2 现有方法的不足

综上所述，现有方法存在以下不足：
1. PID：抗风扰能力弱，参数依赖经验
2. ADRC：带宽整定缺乏系统方法
3. MPC：计算开销大，嵌入式部署困难
4. RL：安全性和可解释性不足

## 2.3 本文方法定位

针对上述不足，本文提出一种基于改进ADRC的抗风扰控制方法，
通过自适应带宽调整和前馈补偿，在保证实时性的同时提高抗风扰性能。

---
[1] PX4 Dev Team, "PX4 Autopilot User Guide," 2024.
[2] Astrom & Hagglund, "PID Controllers," 1995.
[3] 韩京清, "自抗扰控制技术," 2008.
[4] ...
```

### 3.4 如何用 Connected Papers 发现论文脉络

Connected Papers（https://www.connectedpapers.com）是一个可视化文献关系的工具。

**使用方法：**
1. 输入一篇种子论文（你已经读过且觉得重要的论文）
2. 工具会生成一个论文关系图谱
3. 按相关性排序，找到最相关的5-10篇论文
4. 区分"Prior work"（前驱工作）和"Derivative work"（后续工作）

**技巧：**
- 从你精读过的论文开始，找它的相关论文
- 用Semantic Scholar的"References"和"Citations"补充
- 建立一个"领域论文地图"的思维导图

> **📌 本章自查清单**
> - [ ] 我安装并配置了Zotero，建立了论文分类体系
> - [ ] 我能用Google Scholar/Semantic Scholar高效检索论文
> - [ ] 我知道文献综述的4种组织方式
> - [ ] 我能用Connected Papers发现论文脉络
>
> **下一步**：学习如何从文献中发现研究问题 → [第四部分](#第四部分找到你的研究问题)

---

## 第四部分：找到你的研究问题

### 4.1 什么是"好的研究问题"

一个好的研究问题（Research Question）应该满足：

1. **明确性**：问题具体，不是"如何提高无人机性能"这种太泛的问题
2. **可解决性**：在你的能力和时间范围内可以尝试解决
3. **有价值**：解决了对领域有贡献，不是无意义的重复
4. **有创新性**：至少和现有方法有所不同

**坏问题 vs 好问题：**

| 坏问题 | 好问题 |
|--------|--------|
| "如何让无人机更好" | "在低算力平台上如何实现实时避障" |
| "PID控制研究" | "基于ADRC的四旋翼抗风扰控制方法" |
| "无人机路径规划" | "城市复杂环境下多无人机协同路径规划" |

### 4.2 从现有论文中挖掘问题的5种方法

**方法1：读论文的"Future Work"**
每篇论文的结论部分都会讨论局限性和未来工作，这是最直接的问题来源。

**方法2：找对比实验中的弱项**
如果某篇论文在某个指标上表现不好，或者某个场景下效果差，这就是你的切入点。

**方法3：跨领域借鉴**
把A领域的方法应用到B领域。例如，把自动驾驶的避障算法移植到无人机上。

**方法4：工程实践中发现问题**
自己动手做仿真/实物飞行，遇到的实际问题就是最好的研究问题。

**方法5：导师/学长的课题**
最稳妥的方式。导师通常有明确的研究方向和待解决的问题。

### 4.3 无人机飞控领域的热门研究方向（2024-2026）

**热点方向一：基于深度学习的飞行控制**
- 用神经网络替代传统PID控制器
- 端到端学习：从传感器输入直接到控制输出
- 关键词：Deep RL, Neural ODE, Imitation Learning

**热点方向二：安全自主飞行**
- 避障、故障诊断、安全着陆
- 安全约束下的强化学习（Safe RL）
- 关键词：Control Barrier Function, Safety Filter, MPSC

**热点方向三：多无人机协同**
- 编队控制、任务分配、通信拓扑
- 分布式控制 vs 集中式控制
- 关键词：Consensus, Formation, Swarm

**热点方向四：视觉导航与SLAM**
- 无GPS环境下的自主导航
- 视觉惯性里程计（VIO）
- 关键词：VINS, ORB-SLAM, Event Camera

**热点方向五：eVTOL与低空经济**
- 城市空中交通（UAM）
- 垂直起降固定翼控制
- 关键词：eVTOL, Urban Air Mobility, Transition Control

**热点方向六：LLM+无人机**
- 用大语言模型理解自然语言指令
- 人机交互式飞行任务
- 关键词：LLM, Vision-Language Model, Human-UAV Interaction

### 4.4 本科生如何选择合适的课题

**选择课题的四个原则：**

1. **可复现优先**：先复现已有工作，不要上来就创新
2. **有代码参考**：选有开源代码的方向，节省开发时间
3. **仿真可行**：不需要昂贵硬件，用仿就能验证
4. **导师认可**：确保你的方向在导师的研究范围内

**推荐的本科生入门课题：**
- 在PX4上实现并对比多种PID调参方法
- 复现Fast-Planner或Ego-Planner的路径规划算法
- 搭建ROS2+PX4仿真环境并实现offboard控制
- 对比PID/ADRC/MPC在不同扰动条件下的控制效果
- 基于gym-pybullet-drones的无人机强化学习控制入门

> **📌 本章自查清单**
> - [ ] 我能区分"好问题"和"坏问题"
> - [ ] 我掌握了5种从论文中挖掘问题的方法
> - [ ] 我确定了1-2个感兴趣的研究方向
> - [ ] 我和导师讨论过课题方向
>
> **下一步**：学习研究方法论，设计严谨的实验 → [第五部分](#第五部分研究方法论)

---

## 第五部分：研究方法论

### 5.1 对比实验法：最常用的科研范式

对比实验是验证你方法有效性的**最核心手段**。

**对比实验的设计原则：**
- **公平对比**：相同的数据集、相同的硬件、相同的评估指标
- **充分对比**：至少对比3-5个现有方法（SOTA方法）
- **全面评估**：不只看主要指标，还要看计算时间、内存占用等

**对比实验模板：**
```
实验设置：
- 硬件：Intel i7-12700H, 16GB RAM, RTX 3060
- 软件：Ubuntu 22.04, ROS2 Humble, PX4 v1.15
- 数据集：自建仿真场景（3个难度级别）
- 评估指标：轨迹跟踪误差、计算时间、最大速度

对比方法：
- 基线1：传统PID（PX4默认）
- 基线2：LQR控制器
- 基线3：MPC控制器
- 本文方法：基于ADRC的自适应控制

实验次数：每个场景运行20次，取均值和标准差
```

### 5.2 消融实验：证明你的创新点

消融实验（Ablation Study）是证明你方法中**每个组件都有用**的实验。

**消融实验思路：**
如果你的方法包含三个创新点A、B、C，那么：

| 配置 | A | B | C | 效果 |
|------|---|---|---|------|
| 完整方法 | ✓ | ✓ | ✓ | 最好 |
| 去掉A | ✗ | ✓ | ✓ | 下降 |
| 去掉B | ✓ | ✗ | ✓ | 下降 |
| 去掉C | ✓ | ✓ | ✗ | 下降 |
| 基线（全去掉） | ✗ | ✗ | ✗ | 最差 |

### 5.3 仿真验证 vs 实物验证

| 维度 | 仿真验证 | 实物验证 |
|------|---------|---------|
| **成本** | 低（只需电脑） | 高（需要硬件） |
| **可重复性** | 高（完全可控） | 低（受环境影响） |
| **说服力** | 中等 | 高（更接近真实） |
| **适用阶段** | 算法开发初期 | 算法验证后期 |
| **推荐度** | ★★★★★（本科生首选） | ★★★（有条件再做） |

**本科生建议：** 以仿真验证为主。PX4 SITL + Gazebo已经足够模拟真实飞行场景。

### 5.4 如何设计一个严谨的实验

**实验设计清单：**

- [ ] 明确实验目的：这个实验要验证什么假设？
- [ ] 控制变量：只改变一个因素，其他保持不变
- [ ] 重复实验：每个实验至少运行5-10次
- [ ] 统计显著性：报告均值±标准差，必要时做t检验
- [ ] 对比基线：至少有一个合理的基线方法
- [ ] 评估指标：选择领域公认的评价指标
- [ ] 消融实验：证明每个组件的贡献
- [ ] 参数敏感性：分析关键参数对结果的影响
- [ ] 计算效率：报告运行时间/计算资源需求

### 5.5 数据分析与可视化

**Python 数据分析工具链：**
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# 数据处理
data = pd.read_csv('experiment_results.csv')

# 统计分析
summary = data.groupby('method')['tracking_error'].agg(['mean', 'std'])
print(summary)

# 可视化
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 柱状图对比
sns.barplot(data=data, x='method', y='tracking_error', ax=axes[0])
axes[0].set_title('Tracking Error Comparison')

# 箱线图分布
sns.boxplot(data=data, x='method', y='computation_time', ax=axes[1])
axes[1].set_title('Computation Time Distribution')

plt.tight_layout()
plt.savefig('results.pdf', dpi=300, bbox_inches='tight')
```

> **📌 本章自查清单**
> - [ ] 我理解对比实验、消融实验的设计原则
> - [ ] 我能用Python做基础的数据分析和可视化
> - [ ] 我知道仿真验证和实物验证的适用场景
> - [ ] 我能设计一个包含对比实验和消融实验的实验方案
>
> **下一步**：搭建无人机飞控仿真环境 → [第六部分](#第六部分无人机飞控实验环境搭建)

---

## 第六部分：无人机飞控实验环境搭建

### 6.1 开发环境配置

**推荐环境配置：**

| 组件 | 推荐选择 | 备选 |
|------|---------|------|
| 操作系统 | Ubuntu 22.04 LTS | Windows 11 + WSL2 |
| ROS版本 | ROS2 Humble | ROS2 Iron |
| 飞控固件 | PX4 v1.15+ | ArduPilot 4.5+ |
| 仿真器 | Gazebo (新版) | jMAVSim |
| 编程语言 | C++17 / Python 3.10 | MATLAB R2024a |
| IDE | VS Code + PlatformIO | CLion |
| 版本控制 | Git + GitHub | — |

**WSL2 安装 ROS2 的步骤（Windows 用户）：**
```bash
# 1. 安装 WSL2
wsl --install -d Ubuntu-22.04

# 2. 安装 ROS2
sudo apt update && sudo apt install -y curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update && sudo apt install -y ros-humble-desktop

# 3. 安装 PX4
git clone https://github.com/PX4/PX4-Autopilot.git --recursive
cd PX4-Autopilot
bash ./Tools/setup/ubuntu.sh

# 4. 编译并启动 SITL
make px4_sitl gz_x500
```

### 6.2 PX4 SITL 仿真环境

PX4 SITL（Software In The Loop）是最常用的飞控仿真环境。

**核心概念：**
- SITL：软件在环仿真，飞控代码在电脑上运行
- HITL：硬件在环仿真，飞控硬件连接电脑运行
- Gazebo：物理仿真引擎，模拟真实物理环境

**PX4 SITL 基本使用：**
```bash
# 启动四旋翼仿真
cd PX4-Autopilot
make px4_sitl gz_x500

# 在另一个终端启动 QGroundControl
# 或使用 MAVLink 连接到仿真
```

**PX4 Offboard控制示例（Python）：**
```python
#!/usr/bin/env python3
"""PX4 Offboard control example - 起飞并悬停"""
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy
from px4_msgs.msg import OffboardControlMode, TrajectorySetpoint, VehicleCommand

class OffboardTakeoff(Node):
    def __init__(self):
        super().__init__('offboard_takeoff')
        
        self.offboard_mode_pub = self.create_publisher(
            OffboardControlMode, '/fmu/in/offboard_control_mode', 10)
        self.trajectory_pub = self.create_publisher(
            TrajectorySetpoint, '/fmu/in/trajectory_setpoint', 10)
        self.vehicle_cmd_pub = self.create_publisher(
            VehicleCommand, '/fmu/in/vehicle_command', 10)
        
        self.timer = self.create_timer(0.1, self.timer_callback)
        self.offboard_setpoint_counter = 0
        
    def timer_callback(self):
        self.publish_offboard_control_mode()
        
        if self.offboard_setpoint_counter == 10:
            self.arm()
            self.takeoff()
        
        if self.offboard_setpoint_counter < 11:
            self.offboard_setpoint_counter += 1
    
    def publish_offboard_control_mode(self):
        msg = OffboardControlMode()
        msg.position = True
        msg.timestamp = int(self.get_clock().now().nanoseconds / 1000)
        self.offboard_mode_pub.publish(msg)
    
    def arm(self):
        msg = VehicleCommand()
        msg.command = VehicleCommand.VEHICLE_CMD_COMPONENT_ARM_DISARM
        msg.param1 = 1.0
        msg.timestamp = int(self.get_clock().now().nanoseconds / 1000)
        self.vehicle_cmd_pub.publish(msg)
        self.get_logger().info('Arm command sent')
    
    def takeoff(self):
        msg = TrajectorySetpoint()
        msg.position = [0.0, 0.0, -5.0]  # NED frame, 5m up
        msg.timestamp = int(self.get_clock().now().nanoseconds / 1000)
        self.trajectory_pub.publish(msg)
        self.get_logger().info('Takeoff command sent')

def main():
    rclpy.init()
    node = OffboardTakeoff()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**PX4 环境搭建常见报错与解决：**

| 报错 | 原因 | 解决方案 |
|------|------|---------|
| `make px4_sitl gz_x500` 卡住 | Gazebo未安装或版本不对 | `sudo apt install gz-harmonic` 或用 `make px4_sitl gazebo-classic` |
| `ModuleNotFoundError: No module named 'empy'` | Python依赖缺失 | `pip3 install empy==3.3.4 pyros-genmsg` |
| `Could not find a package configuration file for "gazebo"` | Gazebo未正确安装 | `bash ./Tools/setup/ubuntu.sh` 重新安装依赖 |
| `Connection refused` Offboard无响应 | QGC未启动或UDP端口不对 | 确认QGC已启动，检查 `localhost:14540` |
| WSL2中GUI打不开 | WSL2无图形界面 | 安装VcXsrv或WSLg（Win11自带） |
| `fatal error: Python.h: No such file or directory` | Python开发包缺失 | `sudo apt install python3-dev` |

### 6.3 ArduPilot 仿真环境

ArduPilot是另一个主流开源飞控，社区活跃，文档丰富。

```bash
# 安装 ArduPilot
git clone https://github.com/ArduPilot/ardupilot.git --recursive
cd ardupilot
Tools/environment_install/install-prereqs-ubuntu.sh -y

# 编译 SITL
cd ArduCopter
../waf configure --board sitl
../waf copter

# 启动仿真
sim_vehicle.py -v ArduCopter --map --console
```

### 6.4 ROS2 + Gazebo 联合仿真

ROS2 + Gazebo是做无人机科研最常用的仿真组合。

**推荐仿真平台：XTDrone**
```bash
# XTDrone 是国内最流行的无人机仿真平台
git clone https://github.com/robin-shaun/XTDrone.git
cd XTDrone
catkin_make

# 启动 PX4 + ROS2 + Gazebo 仿真
cd launch
roslaunch px4_encoder.launch
```

### 6.5 MATLAB/Simulink 仿真

MATLAB/Simulink适合做控制算法的理论验证和快速原型开发。

**常用工具箱：**
- Simulink：控制系统建模与仿真
- Aerospace Toolbox：航空器建模
- Robotics System Toolbox：机器人仿真
- Reinforcement Learning Toolbox：强化学习

### 6.6 实物飞行平台搭建

**入门级硬件推荐：**
| 组件 | 推荐型号 | 价格（参考） |
|------|---------|------------|
| 飞控板 | Pixhawk 6C / Holybro X500 V2 | ¥500-1500 |
| 机架 | Holybro X500 / 自组四旋翼 | ¥200-800 |
| 电机 | T-Motor F40 Pro II (KV920) | ¥400（一套） |
| 电调 | T-Motor FLAME 30A | ¥200（一套） |
| 电池 | Tattu 4S 1500mAh | ¥150 |
| 遥控器 | RadioMaster TX16S | ¥500 |
| GPS | Holybro M8N | ¥200 |

### 6.7 实用代码库：PID/ADRC/MPC 控制器实现

以下代码示例可直接用于仿真实验。

**PID 控制器（Python）：**
```python
import numpy as np

class PIDController:
    """经典PID控制器，适用于四旋翼姿态控制"""
    
    def __init__(self, kp, ki, kd, dt=0.01):
        self.kp = kp
        self.ki = ki
        self.kd = kd
        self.dt = dt
        self.integral = 0.0
        self.prev_error = 0.0
        self.integral_limit = 10.0  # 积分抗饱和
        
    def update(self, error):
        """计算PID输出"""
        # 比例项
        p_term = self.kp * error
        
        # 积分项（带抗饱和）
        self.integral += error * self.dt
        self.integral = np.clip(self.integral, -self.integral_limit, self.integral_limit)
        i_term = self.ki * self.integral
        
        # 微分项（带滤波）
        derivative = (error - self.prev_error) / self.dt
        d_term = self.kd * derivative
        
        self.prev_error = error
        return p_term + i_term + d_term
    
    def reset(self):
        self.integral = 0.0
        self.prev_error = 0.0

# 使用示例：四旋翼高度控制
pid_alt = PIDController(kp=2.5, ki=0.8, kd=1.2, dt=0.01)
target_alt = 5.0  # 目标高度5米
current_alt = 0.0

for step in range(1000):
    error = target_alt - current_alt
    thrust = pid_alt.update(error)
    # thrust 发送给飞控...
```

**ADRC 控制器（Python）：**
```python
import numpy as np

class ADRCController:
    """自抗扰控制器（ADRC）- 韩京清方法
    核心思想：ESO估计总扰动 → 补偿扰动 → 简化为积分器链控制
    """
    
    def __init__(self, b0, w0, wc, dt=0.01):
        """
        b0: 控制增益估计值
        w0: 扩展状态观测器（ESO）带宽
        wc: 控制器带宽
        dt: 时间步长
        """
        self.b0 = b0
        self.w0 = w0
        self.wc = wc
        self.dt = dt
        
        # ESO参数（带宽法整定）
        self.beta1 = 3 * w0
        self.beta2 = 3 * w0**2
        self.beta3 = w0**3
        
        # 控制器参数
        self.k1 = wc**2
        self.k2 = 2 * wc
        
        # ESO状态
        self.z1 = 0.0  # 状态估计
        self.z2 = 0.0  # 速度估计
        self.z3 = 0.0  # 扰动估计
        
    def update(self, target, measurement):
        """ADRC控制更新"""
        # 1. ESO更新（三阶扩张状态观测器）
        e_eso = measurement - self.z1
        self.z1 += self.dt * (self.z2 + self.beta1 * e_eso)
        self.z2 += self.dt * (self.b0 * 0 + self.z3 + self.beta2 * e_eso)  # u暂时为0
        self.z3 += self.dt * (self.beta3 * e_eso)
        
        # 2. 误差计算
        e1 = target - self.z1
        e2 = 0 - self.z2  # 参考速度为0
        
        # 3. 控制律（含扰动补偿）
        u0 = self.k1 * e1 + self.k2 * e2
        u = (u0 - self.z3) / self.b0  # 扰动补偿
        
        return u
    
    def reset(self):
        self.z1 = self.z2 = self.z3 = 0.0

# 使用示例
adrc = ADRCController(b0=1.0, w0=50, wc=10, dt=0.01)
target = 5.0
measurement = 0.0

for step in range(1000):
    u = adrc.update(target, measurement)
    # u 发送给飞控...
```

**MPC 控制器（Python + CasADi）：**
```python
import numpy as np
from casadi import *

class MPCController:
    """简化版MPC控制器 - 四旋翼高度控制"""
    
    def __init__(self, dt=0.1, N=20, Q=10.0, R=0.1):
        self.dt = dt
        self.N = N  # 预测步长
        self.Q = Q  # 状态权重
        self.R = R  # 控制权重
        
    def solve(self, x0, target):
        """求解MPC优化问题"""
        opti = Opti()
        
        # 决策变量
        x = opti.variable(self.N + 1)  # 状态轨迹
        u = opti.variable(self.N)       # 控制输入
        
        # 目标函数
        cost = 0
        for k in range(self.N):
            cost += self.Q * (x[k] - target)**2 + self.R * u[k]**2
        opti.minimize(cost)
        
        # 约束
        opti.subject_to(x[0] == x0)
        for k in range(self.N):
            # 动力学约束：x[k+1] = x[k] + dt * u[k]
            opti.subject_to(x[k+1] == x[k] + self.dt * u[k])
            # 控制约束
            opti.subject_to(opti.bounded(-2.0, u[k], 2.0))
        
        # 求解
        opti.solver('ipopt')
        sol = opti.solve()
        
        return sol.value(u[0])  # 返回第一步控制量

# 使用示例
mpc = MPCController()
x0 = 0.0
target = 5.0
u = mpc.solve(x0, target)
```

### 6.8 PX4 Offboard 控制进阶：编写自定义控制器

**在 PX4 中集成自定义控制算法的步骤：**

1. **理解 PX4 架构**：
   - uORB 消息总线：所有模块通过 pub/sub 通信
   - 模块入口：`src/modules/` 下的各模块
   - 控制分配：`control_allocator` 将控制指令分配到电机

2. **编写 offboard 控制节点（C++）：**
```cpp
// my_controller.cpp - 自定义offboard控制器
#include <px4_platform_common/px4_config.h>
#include <px4_platform_common/defines.h>
#include <modules/px4_modules.h>
#include <uORB/topics/vehicle_attitude.h>
#include <uORB/topics/actuator_controls.h>

class MyController : public ModuleBase<MyController>
{
public:
    int init() override { /* 初始化 */ }
    int task_spawn() override { /* 启动线程 */ }
    void run() override {
        // 1. 订阅姿态数据
        // 2. 运行自定义控制算法
        // 3. 发布控制指令到 actuator_controls
    }
};
```

3. **在 QGroundControl 中切换到 Offboard 模式**
4. **发送控制指令到 `/fmu/in/vehicle_command`**

> **📌 本章自查清单**
> - [ ] 我能在PX4 SITL中运行仿真并观察无人机行为
> - [ ] 我理解PX4的uORB消息架构
> - [ ] 我能用Python编写Offboard控制节点
> - [ ] 我至少复现过一个控制算法（PID/ADRC/MPC）
> - [ ] 我了解XTDrone/Gazebo仿真平台的基本使用
>
> **下一步**：学习论文写作，将研究成果转化为学术论文 → [第七部分](#第七部分论文写作--从零到发表)

---

## 第七部分：论文写作 — 从零到发表

### 7.1 论文写作的总体思路

**不要按顺序写！** 推荐的写作顺序：

```
图表 → 方法 → 实验 → 引言 → 相关工作 → 结论 → 摘要 → 标题
```

**原因：**
- 图表是论文的骨架，先确定图表结构
- 方法和实验是核心内容，先写出来
- 引言需要引用全文，最后写更准确
- 摘要和标题是全文的浓缩，最后提炼

### 7.2 各部分写作技巧

**Abstract（摘要）—— 4句话结构：**
1. 背景+问题（1句）
2. 现有方法的不足（1句）
3. 本文方法（1-2句）
4. 实验结果（1句）

**Introduction（引言）—— 倒三角结构：**
```
第一段：大背景（无人机的应用越来越广...）
第二段：具体问题（飞行控制面临XX挑战...）
第三段：现有方法及不足（PID有XX问题，ADRC有XX问题...）
第四段：本文贡献（本文提出XX方法，主要贡献如下...）
第五段：论文组织（本文其余部分组织如下...）
```

**Method（方法）—— 公式+图+文字：**
- 先用一张算法框架图展示整体流程
- 数学符号定义要清晰完整
- 每个公式后面都要有文字解释
- 算法伪代码让读者更容易复现

**Experiments（实验）—— 数据说话：**
- 实验设置要详细到别人能复现
- 结果用表格呈现，用图表展示趋势
- 讨论部分解释为什么你的方法更好
- 消融实验和参数分析不能省

### 7.3 LaTeX 论文写作入门

**为什么用LaTeX而不是Word？**
- 排版美观，公式编辑强大
- 参考文献管理自动化
- 期刊/会议模板直接使用
- 学术界的事实标准

**Overleaf 快速入门：**
1. 注册 https://www.overleaf.com
2. 选择一个模板（如 IEEE Conference Template）
3. 在线编辑，自动编译

**LaTeX 基础代码示例：**
```latex
\documentclass[conference]{IEEEtran}
\usepackage{cite}
\usepackage{amsmath,amssymb,amsfonts}
\usepackage{graphicx}

\begin{document}

\title{基于ADRC的四旋翼无人机抗风扰控制方法}

\author{
\IEEEauthorblockN{姓名}
\IEEEauthorblockA{学校名称\\邮箱}
}

\maketitle

\begin{abstract}
针对四旋翼无人机在风扰环境下的控制精度问题，本文提出一种基于自抗扰控制（ADRC）的改进方法...
\end{abstract}

\begin{keywords}
四旋翼, 自抗扰控制, 抗风扰, 飞行控制
\end{keywords}

\section{引言}
近年来，无人机在...

\section{方法}
\subsection{系统建模}
四旋翼的动力学模型可以表示为：
\begin{equation}
M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q) = \tau
\end{equation}

\section{实验}
\subsection{实验设置}
\subsection{对比实验结果}

\section{结论}
本文提出了...

\bibliographystyle{IEEEtran}
\bibliography{references}

\end{document}
```

### 7.4 英文学术写作规范

**常见错误：**
- ❌ "We propose a new method to solve this problem." → 太模糊
- ✅ "We propose a novel ADRC-based controller that explicitly estimates and compensates for wind disturbances." → 具体明确

**学术写作常用句型（按论文部分分类）：**

**引言（Introduction）：**
- 背景引入：`In recent years, ... has received increasing attention due to ...`
- 现有方法不足：`However, existing methods suffer from ...` / `... remains a challenging problem due to ...`
- 本文贡献：`To address this issue, we propose ...` / `The main contributions of this paper are as follows: ...`
- 论文结构：`The rest of this paper is organized as follows: ...`

**方法（Method）：**
- 架构描述：`The overall architecture of our method is shown in Fig. X.`
- 具体步骤：`Specifically, we first ...` / `Given the input ..., we compute ...`
- 关键洞察：`The key insight is that ...` / `The core idea is to ...`
- 公式引用：`As defined in Eq. (X), ...` / `Substituting (X) into (Y), we obtain ...`

**实验（Experiments）：**
- 实验设置：`We evaluate our method on ... benchmark.` / `The experiments are conducted on ...`
- 结果描述：`As shown in Table X, our method outperforms ... by X%.`
- 分析讨论：`The results demonstrate that ...` / `This can be attributed to ...`
- 消融实验：`To validate the contribution of each component, we conduct ablation studies.`

**结论（Conclusion）：**
- 总结贡献：`In this paper, we proposed ...`
- 未来工作：`In the future, we plan to ...` / `One promising direction is ...`

**审稿回复（Rebuttal）：**
- 感谢：`We sincerely thank the reviewer for the constructive comments.`
- 修改说明：`We have carefully addressed all the issues raised. Below is our point-by-point response.`
- 具体回复：`As suggested, we have ... Please see Page X, Line Y in the revised manuscript [highlighted in blue].`

**写作注意事项：**
- 避免使用"I"或"We think"，使用"We propose/demonstrate/show"
- 避免口语化表达（"a lot of" → "numerous"）
- 时态使用：已知事实用现在时，已完成工作用过去时
- 缩写首次出现时要写全称

### 7.5 如何画出高水平的论文图表

**图表制作工具：**

| 工具 | 适用场景 | 推荐度 |
|------|---------|--------|
| **Matplotlib** | Python数据可视化 | ★★★★★ |
| **MATLAB** | 控制系统曲线 | ★★★★★ |
| **draw.io** | 算法框架图 | ★★★★ |
| **TikZ/PGFplots** | LaTeX内嵌图 | ★★★★ |
| **Inkscape** | 矢量图编辑 | ★★★ |
| **Visio** | 流程图/架构图 | ★★★ |

**论文图表规范：**
- 分辨率 ≥ 300 DPI
- 使用矢量图（PDF/SVG）而非位图（PNG/JPG）
- 字体大小：正文图表中不小于 8pt
- 线条粗细：至少 1.5pt
- 颜色使用色盲友好的配色方案
- 每张图都要有清晰的标题和坐标轴标签

### 7.6 论文写作模板与示例

**推荐模板来源：**
- Overleaf 官方模板库：https://www.overleaf.com/latex/templates
- IEEE 官方模板：https://www.ieee.org/conferences/paper-template
- ACM 模板：https://www.acm.org/publications/proceedings-template

**论文写作实战：标题和摘要示例**

```latex
% 标题：简洁、具体、包含关键词
\title{An Improved ADRC-Based Controller for Quadrotor UAVs 
       Under Wind Disturbances with Adaptive Bandwidth Tuning}

% 摘要：4句话结构
\begin{abstract}
Quadrotor UAVs face significant challenges in maintaining stable flight 
under wind disturbances, where traditional PID controllers exhibit 
limited robustness.                          % 第1句：背景+问题

Existing active disturbance rejection control (ADRC) methods require 
manual bandwidth tuning, which is time-consuming and 
environment-dependent.                      % 第2句：现有方法不足

This paper proposes an improved ADRC controller with adaptive bandwidth 
adjustment based on real-time disturbance estimation, enabling automatic 
tuning of the extended state observer (ESO) bandwidth.  % 第3句：本文方法

Experimental results on PX4 SITL demonstrate that the proposed method 
reduces position tracking error by 42\% and improves settling time by 
35\% compared to baseline PID and standard ADRC under varying wind 
conditions.                                 % 第4句：实验结果
\end{abstract}
```

---

## 第八部分：投稿与发表

### 8.1 论文投稿流程

```
完成论文 → 选择目标期刊/会议 → 检查格式要求 → 
提交论文 → 等待审稿（1-3个月） → 收到审稿意见 → 
修改论文 → 重新提交 → 等待最终决定
```

### 8.2 期刊 vs 会议：如何选择

| 维度 | 期刊（Journal） | 会议（Conference） |
|------|---------------|-------------------|
| 审稿周期 | 3-12个月 | 1-3个月 |
| 论文长度 | 10-20页 | 6-8页 |
| 影响力 | 持续引用 | 快速传播 |
| 难度 | 较高 | 中等 |
| 适合场景 | 完整深入的工作 | 快速发表初步成果 |

**本科生建议：** 先投会议（如ICRA、IROS、CCDC），积累经验后再投期刊。

### 8.3 无人机飞控领域的目标期刊和会议

**顶级期刊（SCI）：**
| 期刊 | 影响因子 | 方向 |
|------|---------|------|
| IEEE Trans. on Robotics (T-RO) | 9.4 | 机器人学顶刊 |
| IEEE Trans. on Aerospace and Electronic Systems | 4.4 | 航空航天 |
| IEEE Trans. on Industrial Electronics | 7.5 | 工业电子 |
| IEEE Robotics and Automation Letters (RA-L) | 6.1 | 机器人学 |
| Aerospace Science and Technology | 5.6 | 航空航天 |
| Drones (MDPI) | 4.4 | 无人机专刊 |

**顶级会议：**
| 会议 | 级别 | 方向 |
|------|------|------|
| ICRA | A类 | 机器人学顶会 |
| IROS | A类 | 智能机器人 |
| IEEE CDC | A类 | 控制顶会 |
| ACC | B类 | 美国控制会议 |
| CCDC | — | 中国控制与决策会议（中文） |

### 8.4 审稿意见回复

**审稿意见回复模板：**
```
Dear Reviewer,

We sincerely thank you for the constructive comments. 
We have carefully addressed all the issues raised. 
Below is our point-by-point response.

---
Reviewer Comment 1: [原样引用审稿意见]

Response: We appreciate this insightful comment. 
We have [具体修改内容]. 
Please see Page X, Line Y in the revised manuscript 
[highlighted in blue].

---
...

Best regards,
The Authors
```

### 8.5 本科生如何发表第一篇论文

**最可行的路径：**

1. **参加学科竞赛**：如"挑战杯"、"互联网+"、全国大学生无人机竞赛，竞赛论文可以进一步打磨投稿
2. **投稿中文期刊/会议**：如《飞行力学》、《航空学报》、CCDC等
3. **投稿EI会议**：如ICITE、ICCA等相对容易接收的会议
4. **找导师合作**：加入导师课题组，参与发表

---

## 第九部分：科研工具链大全

### 9.1 文献工具

| 工具 | 用途 | 链接 |
|------|------|------|
| Zotero | 文献管理 | https://www.zotero.org |
| Mendeley | 文献管理 | https://www.mendeley.com |
| Google Scholar | 文献检索 | https://scholar.google.com |
| Semantic Scholar | AI文献发现 | https://www.semanticscholar.org |
| Connected Papers | 论文关系图谱 | https://www.connectedpapers.com |
| Research Rabbit | 文献推荐 | https://www.researchrabbit.ai |
| Elicit | AI文献分析 | https://elicit.com |

### 9.2 写作工具

| 工具 | 用途 | 链接 |
|------|------|------|
| Overleaf | 在线LaTeX编辑 | https://www.overleaf.com |
| Grammarly | 英文语法检查 | https://www.grammarly.com |
| QuillBot | 改写/润色 | https://www.quillbot.com |
| Writefull | 学术英语润色 | https://www.writefull.com |
| DeepL | 翻译 | https://www.deepl.com |
| Paperpal | 论文润色 | https://paperpal.com |

### 9.3 实验工具

| 工具 | 用途 | 链接 |
|------|------|------|
| PX4 SITL | 飞控仿真 | https://docs.px4.io |
| Gazebo | 物理仿真 | https://gazebosim.org |
| XTDrone | 无人机综合仿真 | https://github.com/robin-shaun/XTDrone |
| MATLAB/Simulink | 控制算法仿真 | https://www.mathworks.com |
| gym-pybullet-drones | RL仿真环境 | https://github.com/learnsyslab/gym-pybullet-drones |

### 9.4 数据分析工具

| 工具 | 用途 |
|------|------|
| Python (NumPy/Pandas/Matplotlib) | 数据处理与可视化 |
| R/RStudio | 统计分析 |
| Origin | 科学绘图 |
| MATLAB | 数值计算 |

### 9.5 项目管理工具

| 工具 | 用途 |
|------|------|
| Git/GitHub | 版本控制与代码托管 |
| Obsidian/Notion | 笔记与知识管理 |
| Zotero | 文献管理 |
| Miro | 思维导图/白板 |
| Notion/飞书 | 项目进度管理 |

### 9.6 AI 辅助科研工具

| 工具 | 用途 |
|------|------|
| ChatGPT / Claude | 文献理解、写作辅助、代码调试 |
| Elicit | AI文献分析 |
| SciSpace | 论文解读 |
| Consensus | AI学术搜索 |
| Copilot/GitHub Copilot | 编程辅助 |

---

## 第十部分：无人机飞控领域深度资源

### 10.1 开源飞控项目

| 项目 | Stars | 特点 | 推荐度 |
|------|-------|------|--------|
| [PX4-Autopilot](https://github.com/PX4/PX4-Autopilot) | 11.7k | 专业级飞控，ROS2原生支持 | ★★★★★ |
| [ArduPilot](https://github.com/ArduPilot/ardupilot) | 15.1k | 功能最全面，社区最大 | ★★★★★ |
| [esp-drone](https://github.com/espressif/esp-drone) | 1.8k | ESP32迷你无人机，适合入门 | ★★★★ |
| [Avem](https://github.com/but0n/Avem) | 2.8k | STM32轻量级飞控，代码简洁 | ★★★★ |
| [dRehmFlight](https://github.com/nickrehm/dRehmFlight) | 1.4k | Arduino/Teensy飞控，极简入门 | ★★★★ |
| [FMT-Firmware](https://github.com/Firmament-Autopilot/FMT-Firmware) | 705 | 中文社区活跃，适合国内学生 | ★★★ |

### 10.2 路径规划与轨迹优化

| 项目 | Stars | 算法 | 推荐度 |
|------|-------|------|--------|
| [Fast-Planner](https://github.com/HKUST-Aerial-Robotics/Fast-Planner) | 3.3k | 运动学搜索+B样条优化 | ★★★★★ |
| [ego-planner](https://github.com/ZJU-FAST-Lab/ego-planner) | 2.5k | 无ESDF梯度规划 | ★★★★★ |
| [FUEL](https://github.com/HKUST-Aerial-Robotics/FUEL) | 1.4k | 快速自主探索 | ★★★★ |
| [GCOPTER](https://github.com/ZJU-FAST-Lab/GCOPTER) | 1.2k | MINCO轨迹优化 | ★★★★★ |
| [Faster](https://github.com/mit-acl/faster) | 1.2k | 安全轨迹规划 | ★★★★ |
| [quadrotor](https://github.com/yrlu/quadrotor) | 1.1k | 教学用：Dijkstra/A*/最小snap | ★★★★★ |

### 10.3 控制算法实现

| 项目 | Stars | 算法 | 推荐度 |
|------|-------|------|--------|
| [mavros_controllers](https://github.com/Jaeyoung-Lim/mavros_controllers) | 504 | 几何控制器 | ★★★★ |
| [rpg_quadrotor_control](https://github.com/uzh-rpg/rpg_quadrotor_control) | 710 | ETH四旋翼控制 | ★★★★ |
| [high_mpc](https://github.com/uzh-rpg/high_mpc) | 543 | MPC策略搜索 | ★★★★ |
| [safe-control-gym](https://github.com/learnsyslab/safe-control-gym) | 880 | PID/LQR/MPC/RL对比 | ★★★★★ |
| [gym-pybullet-drones](https://github.com/learnsyslab/gym-pybullet-drones) | 2k | PyBullet无人机RL | ★★★★★ |
| [gymfc](https://github.com/wil3/gymfc) | 440 | RL飞控调参 | ★★★ |

### 10.4 仿真平台对比

| 平台 | Stars | 特点 | 适用场景 |
|------|-------|------|---------|
| [XTDrone](https://github.com/robin-shaun/XTDrone) | 1.6k | 国内最流行，中文文档好 | 综合仿真 |
| [GAAS](https://github.com/generalized-intelligence/GAAS) | 2.1k | 全自主飞行系统 | 自主导航 |
| [aerial-autonomy-stack](https://github.com/JacopoPan/aerial-autonomy-stack) | 426 | ROS2+PX4最新架构 | 前沿研究 |
| [rotors_simulator](https://github.com/ethz-asl/rotors_simulator) | 1.5k | ETH经典仿真器 | 学术研究 |

### 10.5 必读论文清单

**控制算法：**
1. Astrom & Hagglund, "PID Controllers: Theory, Design, and Tuning" — PID经典教材
2. 韩京清, "自抗扰控制技术" — ADRC中文原创
3. Bemporad & Di Marco, "Model Predictive Control" — MPC入门

**四旋翼动力学：**
4. Pounds et al., "Modelling and Control of a Large Quadrotor Robot" (2010)
5. Mahony et al., "Multirotor Aerial Vehicles: Modeling, Estimation, and Control of Quadrotor" (2012)

**路径规划：**
6. Karaman & Frazzoli, "Sampling-based Algorithms for Optimal Motion Planning" (2011)
7. Zhou et al., "Fast-Planner: Fast, Safe, and Computationally Efficient Trajectory Planning" (2019)
8. Wang et al., "Ego-Planner: Gradient-Free Local Planner" (2021)

**强化学习控制：**
9. Kaufmann et al., "Deep Drone Acrobatics" (2019)
10. Loquercio et al., "Learning High-Speed Flight in the Wild" (2021)

**视觉导航：**
11. Mur-Artal et al., "ORB-SLAM" (2015)
12. Qin et al., "VINS-Mono: A Robust and Versatile Monocular Visual-Inertial State Estimator" (2018)

### 10.6 GitHub 高星项目导航

**必关注的GitHub组织：**
- [HKUST-Aerial-Robotics](https://github.com/HKUST-Aerial-Robotics) — 港科大空中机器人
- [ZJU-FAST-Lab](https://github.com/ZJU-FAST-Lab) — 浙大FAST实验室
- [mit-acl](https://github.com/mit-acl) — MIT自主控制实验室
- [uzh-rpg](https://github.com/uzh-rpg) — 苏黎世大学机器人学
- [ethz-asl](https://github.com/ethz-asl) — ETH苏黎世自主系统
- [PX4](https://github.com/PX4) — PX4官方
- [ArduPilot](https://github.com/ArduPilot) — ArduPilot官方

---

## 第十一部分：成长路线图

### 11.1 大二下学期：打基础阶段（2026年3月-7月）

| 周次 | 任务 | 产出 |
|------|------|------|
| 1-2 | 安装Ubuntu+ROS2+PX4环境 | 环境搭建完成 |
| 3-4 | 学习C++/Python基础，阅读PX4代码架构 | 能读懂PX4核心代码 |
| 5-6 | 精读5篇PID/ADRC经典论文 | 论文笔记5篇 |
| 7-8 | 在PX4上实现PID控制并调参 | 仿真中实现基本控制 |
| 9-10 | 搭建XTDrone仿真环境 | 仿真环境运行 |
| 11-12 | 复现一篇路径规划论文 | 代码+笔记 |
| 13-14 | 泛读20篇领域论文 | 论文阅读记录表 |
| 15-16 | 确定研究方向，和导师讨论 | 明确课题 |

### 11.2 大三上学期：科研启动阶段（2026年9月-2027年1月）

| 周次 | 任务 | 产出 |
|------|------|------|
| 1-4 | 深入研究选定方向，精读相关论文 | 文献综述初稿 |
| 5-8 | 设计并实现算法，搭建实验环境 | 算法代码 |
| 9-12 | 运行对比实验，收集数据 | 实验结果表格/图表 |
| 13-14 | 撰写论文初稿 | 论文初稿 |
| 15-16 | 投稿会议/期刊 | 完成投稿 |

### 11.3 大三下学期：成果产出阶段（2027年3月-7月）

- 根据审稿意见修改论文
- 深化研究，扩展实验
- 准备第二篇论文
- 参加学术会议/报告

### 11.4 大四：发表与升学（2027年9月-2028年6月）

- 完成论文发表
- 保研/考研/申请出国
- 毕业设计（可以是科研工作的延伸）

---

## 第十二部分：科研心态与时间管理

### 12.1 本科科研的常见心态问题

**问题1："我什么都不会，怎么开始科研？"**
- 事实：科研就是学习的过程。没有人天生就会。你的导师、学长也是从零开始的。
- 对策：从"复现"开始，不需要创新。复现本身就是一种学习。

**问题2："我读不懂论文怎么办？"**
- 事实：第一篇论文读不懂是正常的。读到第10篇就会有感觉。
- 对策：先读中文论文，再读英文论文。先读综述，再读具体方法。

**问题3："我做的方向有没有意义？"**
- 事实：你不需要自己判断。导师选的方向一定是有意义的。
- 对策：先执行，再思考。不要在选择方向上花太多时间。

**问题4："做了很久没有成果怎么办？"**
- 事实：科研中失败是常态。大部分实验都是失败的，只有少数成功。
- 对策：记录每一次失败，它们都是论文中"实验分析"部分的素材。

**问题5："别人比我进度快怎么办？"**
- 事实：科研不是赛跑。每个人的方向不同，进度不同。
- 对策：关注自己的进步，不要和别人比较。

### 12.2 科研时间管理

**推荐的时间分配：**

| 阶段 | 每周时间分配 |
|------|-------------|
| 论文阅读 | 5-8小时 |
| 编程实现 | 8-12小时 |
| 实验调试 | 5-8小时 |
| 写作整理 | 2-4小时 |
| **合计** | **20-32小时** |

**高效科研习惯：**
- **固定时间段**：每天留出2-3小时的"科研时间"，保持节奏
- **番茄工作法**：25分钟专注 + 5分钟休息，4个番茄后长休息
- **记录日志**：每天记录"今天做了什么，遇到了什么问题，明天要做什么"
- **周会汇报**：每周和导师/学长汇报进度，获取反馈

**科研日志模板（每天5分钟）：**
```markdown
# 科研日志 - 2026-05-12

## 今天做了什么
- [ ] 阅读论文：XXX et al., "XXX" (2024) - 精读
- [ ] 编码：实现了XXX算法的Python版本
- [ ] 实验：运行了PID vs ADRC对比实验

## 遇到的问题
- PX4 SITL中Offboard模式切换失败，可能是消息频率不够
- ESO参数w0=50时振荡，需要降低到w0=30

## 明天计划
- [ ] 调试Offboard模式问题
- [ ] 运行w0=30的实验
- [ ] 泛读2篇新的路径规划论文

## 今日收获
- 理解了ESO带宽与响应速度的关系
- Offboard模式需要以>2Hz发送心跳
```

**实验记录模板：**
```markdown
# 实验记录 - PID vs ADRC 抗风扰对比

## 实验目的
验证ADRC在风扰条件下的控制精度优于PID

## 实验设置
- 环境：PX4 SITL + Gazebo
- 风扰设置：正弦风，幅值3m/s，周期5s
- PID参数：kp=2.5, ki=0.8, kd=1.2
- ADRC参数：b0=1.0, w0=50, wc=10
- 每组实验运行10次，记录均值和标准差

## 实验结果
| 方法 | 平均跟踪误差(m) | 最大误差(m) | 标准差 |
|------|----------------|------------|--------|
| PID  | 0.45           | 1.2        | 0.12   |
| ADRC | 0.26           | 0.68       | 0.08   |

## 分析
ADRC的ESO能实时估计风扰并补偿，因此跟踪误差降低42%。

## 问题与改进
- w0=50时有轻微振荡，考虑降到w0=30再测试
- 需要增加阵风（非正弦风）的实验
```

### 12.3 避免常见坑

| 坑 | 表现 | 解决 |
|----|------|------|
| 完美主义 | 总想把代码写到完美才开始实验 | 先跑通再优化 |
| 孤军奋战 | 一个人死磕一个问题好几天 | 及时问导师/学长 |
| 方向漂移 | 做着做着换方向 | 先和导师确认再动 |
| 不做记录 | 做完实验就忘 | 养成写实验日志的习惯 |
| 只看不做 | 读了很多论文但不动手 | 每读一篇论文就尝试复现核心代码 |
| 只做不看 | 一直在写代码但不读论文 | 每周至少精读2篇论文 |

---

## 第十三部分：如何找导师与加入课题组

### 13.1 为什么要找导师

- **方向指导**：导师能帮你选择有价值的研究方向
- **资源支持**：计算资源、实验设备、学术网络
- **论文合作**：导师可以作为论文合作者，增加论文可信度
- **推荐信**：保研/出国需要强有力的推荐信

### 13.2 如何找到合适的导师

**第一步：了解本校的科研方向**
- 查看学院官网的教师主页
- 看老师的论文发表记录（Google Scholar搜索）
- 了解老师最近在做什么项目

**第二步：评估导师是否适合你**
| 维度 | 好导师的特征 |
|------|-------------|
| 研究方向 | 和你的兴趣匹配 |
| 指导风格 | 定期meeting，给具体反馈 |
| 学生发展 | 有学生发表过论文 |
| 时间精力 | 有时间指导本科生 |
| 资源条件 | 有实验室/计算资源 |

**第三步：主动联系导师**

**邮件模板：**
```
主题：大二本科生想加入XX老师课题组

尊敬的XX老师：

您好！我是XX学院XX专业大二学生XXX。我对您研究的XX方向非常感兴趣，
特别是您最近发表的论文《XX》（链接）。

我目前的学习情况：
- 专业课：自动控制原理XX分，信号与系统XX分
- 编程能力：熟悉C++/Python，正在学习ROS2
- 已完成：安装了PX4仿真环境，阅读了XX篇相关论文

我希望能在您的指导下开始科研训练。请问您目前是否有招收本科生的计划？
如果方便的话，能否约一个时间面谈？

感谢您百忙之中阅读这封邮件！

此致
敬礼
XXX
XX专业 大二
联系方式：XXX
```

**第四步：准备面谈**
- 精读导师最近的1-2篇论文
- 了解导师课题组的研究方向
- 准备几个你想问的问题
- 展示你已经做过的准备工作（代码/笔记）

### 13.3 加入课题组后的注意事项

- **主动汇报**：每周主动向导师汇报进度
- **做好记录**：每次meeting做笔记
- **执行为主**：先完成导师安排的任务，再提自己的想法
- **尊重时间**：不要在非工作时间打扰导师
- **持续学习**：导师推荐的论文要认真读

---

## 第十四部分：实战案例 — 从零复现一篇论文

### 14.1 为什么从复现开始

复现（Reproduce）别人的论文是科研入门的**最佳路径**：
- 不需要创新，只需要理解并实现
- 检验你是否真正理解了论文的方法
- 积累代码和实验经验
- 发现论文中可能没有提到的细节

### 14.2 复现论文的完整流程

```
选择论文 → 仔细阅读 → 收集代码/数据 → 
搭建环境 → 编码实现 → 调试运行 → 
对比结果 → 分析差异 → 记录总结
```

### 14.3 案例：复现 Ego-Planner 路径规划

**目标论文：** Wang et al., "Fast, Memory-efficient and Online Local Planner for Quadrotors" (2021)

**步骤1：阅读论文**
- 精读Method部分，理解算法流程
- 重点关注：配置空间、梯度计算、B-spline优化
- 画出算法流程图

**步骤2：获取代码**
```bash
# 克隆官方代码
git clone https://github.com/ZJU-FAST-Lab/ego-planner.git --recursive

# 查看README了解依赖和编译方法
cat ego-planner/README.md
```

**步骤3：搭建环境**
```bash
# 安装 ROS2 Humble（如果还没装）
sudo apt install ros-humble-desktop

# 编译ego-planner
cd ~/catkin_ws/src
git clone https://github.com/ZJU-FAST-Lab/ego-planner.git
cd ..
catkin_make
```

**步骤4：运行仿真**
```bash
# 启动仿真
roslaunch ego_planner run_in_gazebo.launch

# 在另一个终端启动RViz可视化
roslaunch ego_planner rviz.launch
```

**步骤5：对比结果**
- 记录规划时间、路径长度、成功率
- 与论文中的数据对比
- 分析差异原因

**步骤6：尝试改进**
- 修改某个参数，观察效果变化
- 尝试替换某个模块
- 这就是你的创新点来源

---

## 附录A：高频术语表

| 术语 | 英文 | 解释 |
|------|------|------|
| PID | Proportional-Integral-Derivative | 比例-积分-微分控制 |
| ADRC | Active Disturbance Rejection Control | 自抗扰控制 |
| MPC | Model Predictive Control | 模型预测控制 |
| LQR | Linear Quadratic Regulator | 线性二次调节器 |
| SITL | Software In The Loop | 软件在环仿真 |
| HITL | Hardware In The Loop | 硬件在环仿真 |
| Offboard | Offboard Mode | 外部控制模式 |
| EKF | Extended Kalman Filter | 扩展卡尔曼滤波 |
| SLAM | Simultaneous Localization and Mapping | 同时定位与建图 |
| VIO | Visual Inertial Odometry | 视觉惯性里程计 |
| RRT* | Rapidly-exploring Random Tree* | 渐近最优快速随机树 |
| B-spline | B样条 | 参数化曲线表示 |
| ESDF | Euclidean Signed Distance Field | 欧几里德符号距离场 |
| MINCO | Minimal Control | 最小化控制表示 |

## 附录B：常见问题解答

**Q: 大二才开始科研，会不会太晚？**
A: 完全不晚。很多高质量的本科生科研都是大二下开始的。关键是方法正确，从复现开始，不要上来就创新。

**Q: 没有导师怎么办？**
A: 主动联系感兴趣的老师。发邮件介绍自己，附上你读过的论文和做的实验。大部分老师都会欢迎主动的学生。也可以先从学长学姐的课题入手。

**Q: 英语不好能做科研吗？**
A: 可以。科研英语是专门的学术英语，和日常英语不同。先读中文论文，再读英文论文。用DeepL/Google Translate辅助。写作用Grammarly+QuillBot。

**Q: 需要多强的数学基础？**
A: 本科水平的线性代数、概率论、自动控制原理就够了。遇到不懂的再补。不要因为数学不好就不敢开始。

**Q: 仿真和实物差距大吗？**
A: 有一定差距，但仿真对于验证算法原理是足够的。先仿真验证，再考虑实物。仿真中遇到的问题（如延迟、噪声）也能学到很多。

**Q: 如何判断一篇论文值不值得精读？**
A: 看三点：(1) 发表在高水平期刊/会议；(2) 被引次数高（>50次）；(3) 与你的研究方向直接相关。满足2个以上就值得精读。

**Q: 保研需要发表论文吗？发表在什么级别？**
A: 不是硬性要求，但有论文是巨大的加分项。一般要求：中文核心期刊/EI会议论文。SCI期刊论文是加分项。大三下学期前完成投稿最佳。

**Q: 本科期间发论文够用吗？**
A: 够用。本科生发EI会议论文或中文核心已经很有竞争力。不要追求SCI顶刊，先把科研流程走通。

**Q: 代码能力不强能做科研吗？**
A: 可以。飞控科研的核心是控制理论理解，不是编程技巧。从Python/MATLAB开始，不需要精通C++。代码可以请同学帮忙或用开源项目。

**Q: 一天应该读多少篇论文？**
A: 初期精读1-2篇/天即可。泛读3-5篇/天。不要追求数量，追求理解深度。读完能用自己的话复述才算读过。

**Q: 实验失败了怎么办？**
A: 记录失败原因，分析问题所在。失败的实验也是有价值的——它告诉你什么方法不可行。论文中"实验分析"部分经常需要讨论失败案例。

**Q: 如何选择适合本科生的课题？**
A: 三个标准：(1) 有开源代码可复现；(2) 仿真环境可搭建；(3) 导师认可。不要选需要昂贵硬件或大量标注数据的方向。

**Q: 做科研会影响课程学习吗？**
A: 不会。科研是课程学习的延伸。学过的自动控制原理、线性代数在科研中都能用到。合理安排时间，科研反而能加深对课程的理解。

**Q: 本科生能发SCI论文吗？**
A: 可以但难度较大。建议先从EI会议/中文核心开始积累经验。如果有导师全力指导，且工作有足够创新性，本科生发SCI是完全可能的。

## 附录C：资源汇总表

### GitHub 高星项目（按主题）

**控制算法：**
| 项目 | Stars | 链接 |
|------|-------|------|
| safe-control-gym | 880 | https://github.com/learnsyslab/safe-control-gym |
| rpg_quadrotor_control | 710 | https://github.com/uzh-rpg/rpg_quadrotor_control |
| mavros_controllers | 504 | https://github.com/Jaeyoung-Lim/mavros_controllers |
| gymfc | 440 | https://github.com/wil3/gymfc |

**路径规划：**
| 项目 | Stars | 链接 |
|------|-------|------|
| Fast-Planner | 3.3k | https://github.com/HKUST-Aerial-Robotics/Fast-Planner |
| ego-planner | 2.5k | https://github.com/ZJU-FAST-Lab/ego-planner |
| FUEL | 1.4k | https://github.com/HKUST-Aerial-Robotics/FUEL |
| GCOPTER | 1.2k | https://github.com/ZJU-FAST-Lab/GCOPTER |
| Faster | 1.2k | https://github.com/mit-acl/faster |
| quadrotor | 1.1k | https://github.com/yrlu/quadrotor |

**仿真平台：**
| 项目 | Stars | 链接 |
|------|-------|------|
| XTDrone | 1.6k | https://github.com/robin-shaun/XTDrone |
| GAAS | 2.1k | https://github.com/generalized-intelligence/GAAS |
| gym-pybullet-drones | 2k | https://github.com/learnsyslab/gym-pybullet-drones |
| rotors_simulator | 1.5k | https://github.com/ethz-asl/rotors_simulator |

**飞控固件：**
| 项目 | Stars | 链接 |
|------|-------|------|
| ArduPilot | 15.1k | https://github.com/ArduPilot/ardupilot |
| PX4-Autopilot | 11.7k | https://github.com/PX4/PX4-Autopilot |
| Avem | 2.8k | https://github.com/but0n/Avem |
| esp-drone | 1.8k | https://github.com/espressif/esp-drone |

### 学习资源

| 资源 | 链接 |
|------|------|
| PX4 官方文档 | https://docs.px4.io |
| ArduPilot 文档 | https://ardupilot.org/dev |
| ROS2 官方教程 | https://docs.ros.org |
| Overleaf LaTeX教程 | https://www.overleaf.com/learn |
| Zotero 官方指南 | https://www.zotero.org/support/start |
| 李沐论文精读 | https://github.com/mli/paper-reading |

---

## 📝 更新日志

| 版本 | 日期 | 变更 |
|------|------|------|
| v3.0 | 2026-05-12 | 深度迭代：学习自查清单+第一周行动+环境报错+科研日志模板+论文写作实战+三条学习路径 |
| v2.0 | 2026-05-12 | 迭代优化：新增3章+代码示例+FAQ扩展+科研全景图 |
| v1.0 | 2026-05-12 | 初始版本，完成全部11章+附录 |

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 License

MIT License

---

> **写在最后**：科研没有捷径，但有方法。这份指南是你的地图，但路要自己走。从今天开始，打开PX4的代码，读第一篇论文，你已经迈出了科研的第一步。加油！🚀
