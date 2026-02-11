<div align="center" style="max-width:900px; margin:0 auto; border:3px solid #111; border-radius:16px; overflow:hidden;">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=300&section=header&text=DroneRail%20数据集%20%F0%9F%9A%84&fontSize=55&fontAlignY=35&desc=铁路基础设施多模态无人机综合检测数据集&descAlignY=60&descSize=20&fontColor=ffffff"
    alt="Header"
    width="900"
    style="display:block;"
  />
  <img
    src="logo.png"
    alt="Local image"
    width="900"
    style="display:block; max-width:800px; width:100%; margin:0 auto;"
  />
</div>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=900&center=true&vCenter=true&width=600&lines=无+人+机+巡+检+%7C+多+模+态+%7C+铁+路+基+础+设+施" alt="Typing SVG" />
</p>
<p align="center">
  <img alt="status" src="https://img.shields.io/badge/状态-公开发布-00d084?style=for-the-badge"/>
  <img alt="modalities" src="https://img.shields.io/badge/模态-可见光图像%20%7C%20红外图像%20%7C%20雷达点云-6a5acd?style=for-the-badge"/>
  <img alt="license" src="https://img.shields.io/badge/权限-仅限研究-1f6feb?style=for-the-badge"/>
</p>
<p align="center">
  <b>语言：</b>
  <a href="./README.md">English</a>
  ·
  <a href="./README_CN.md">中文</a>
</p>


<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&height=2&section=footer" alt="divider"/>
</p>

## 🧭 目录

- [⚡ 亮点概览](#-亮点概览)
- [📌 数据集概述](#-数据集概述)
- [🚆 覆盖的铁路类型](#-覆盖的铁路类型)
- [🧩 覆盖的专业方向](#-覆盖的专业方向)
- [🏗️ 场景与目标对象](#️-场景与目标对象)
- [📷 多模态数据类型](#-多模态数据类型)
- [🌦️ 多样性与真实世界条件](#️-多样性与真实世界条件)
- [📊 数据规模](#-数据规模)
- [🧠 潜在研究方向](#-潜在研究方向)
- [📂 数据集组织结构](#-数据集组织结构)
- [🏞️ 场景类型与典型示例](#-场景类型与典型示例)
- [📜 使用说明与许可](#-使用说明与许可)
- [🏫 发布单位](#-发布单位)
- [⭐ 致谢](#-致谢)
- [📚 参考文献](#-参考文献)

---

## ⚡ 亮点概览

> **为什么选择 DroneRail？** 本数据集面向*真实场景的大规模无人机铁路巡检*，具备**多模态信号**、**多样化环境**与**丰富目标**。

| 🔥 特性 | 含义 |
|---|---|
| **多模态** | RGB / 红外（IR）/ LiDAR 在时间与空间上对齐 |
| **多场景** | 车站、隧道、桥梁、线路区间、声屏障及周边环境 |
| **多任务友好** | 检测 · 分割 · 缺陷分析 · 三维感知 |
| **真实世界多样性** | 季节、天气、光照、视角与复杂背景 |

---

## 📌 数据集概述

> **DroneRail** 是一个面向无人机（UAV）铁路基础设施智能巡检的大规模多模态数据集，支持**计算机视觉**、**三维感知**、**多模态融合**与**智能运维**等研究方向。

<details>
<summary><b>🔎 DroneRail 主要面向哪些问题？</b>（点击展开）</summary>

- 自动化巡检与状态监测
- 面向复杂天气/光照变化的鲁棒识别
- 高精度三维测量与感知
- 多模态对齐与融合以提升可靠性
- 面向数字孪生的场景理解
</details>

## 🚆 覆盖的铁路类型

- 🚄 **高速铁路**
- 🚂 **普速铁路**
- 📦 **货运铁路**
- 🚇 **城市轨道交通**

---

## 🧩 覆盖的专业方向

- 🛤️ **工务专业**
- 🚦 **通信专业**
- ⚡ **电务专业**

---

## 🏗️ 场景与目标对象

### 关键基础设施与场景类型

- **车站**（站内 / 站外）
- **隧道**（洞内 / 洞外）
- **线路区间**
- **桥梁**（桥面 / 侧面 / 桥底）
- **声屏障**
- **接触网系统**
- **通信电塔**
- **铁路周边环境**

<details>
<summary><b>🧱 为什么场景多样性重要？</b>（点击展开）</summary>

场景多样性有助于降低过拟合并提升落地部署可靠性：
- 光照变化（逆光、阴天、低照度）
- 尺度变化（远近导致目标大小不同）
- 遮挡（植被、设施杂乱遮挡）
- 背景混淆（城区 vs. 郊野线路）
</details>

## 📷 多模态数据类型

> **在时间与空间上同步对齐**，便于多模态融合与鲁棒感知。

- 🖼️ **可见光图像（RGB）**
- 🌡️ **红外热成像（IR）**
- ☁️ **LiDAR 点云**

---

## 🌦️ 多样性与真实世界条件

### ✅ 季节变化
- 春 · 夏 · 秋 · 冬

### ✅ 天气条件
- 晴 · 阴 · 雨 · 雪

### ✅ 光照条件
- 白天 · 夜间 · 黄昏 · 黎明 · 阴天 · 逆光 · 低照度 · 高对比

### ✅ 视角变化
- 不同飞行高度、拍摄角度与距离

---

## 📊 数据规模

| 指标 | 规模 |
|---|---:|
| **图像总数** | **3,000,000+** |
| **LiDAR 存储** | **5 TB+** |
| **示例数据** | 见 `samples/` 文件夹 |

> 🧊 **提示：** 存储与 IO 可能成为瓶颈，建议在训练流水线中采用分片（sharding）与流式读取（streaming）。

---

## 🧠 潜在研究方向

- 目标检测与识别  
- 语义分割与实例分割  
- 缺陷检测与状态监测  
- 三维重建与点云理解  
- 多模态感知与数据融合  
- 智能巡检与预测性维护  
- 铁路场景理解与数字孪生构建  

---

## 📂 数据集组织结构

```text
DroneRail/
├── images/
│   ├── scene1/
│   │   ├── annotations/
│   ├── scene2/
│   │   ├── annotations/
│   ...
├── pointclouds/
│   ├── scene1/
│   │   ├── annotations/
│   ├── scene2/
│   │   ├── annotations/
│   ...
├── samples/
│   ├── 1.jpg
│   ├── 2.jpg
│   ├── 3.jpg
│   ├── 4.jpg
```

---

## 🏞️ 场景类型与典型示例

在无人机（UAV）铁路基础设施检查中，环境场景的种类对飞行控制、数据采集及分析产生重要影响。根据环境的开阔程度，可以将场景分为**开放空间**、**半封闭空间**和**密闭空间**。每种类型的场景都有其独特的挑战和要求，具体介绍如下：

### 1️⃣ 开放空间

开放空间通常指的是没有明显障碍物的区域，如铁路轨道、道路或开阔的桥梁等。这些环境允许无人机自由飞行，飞行路径较为开阔，适合进行基础的监控与巡检任务。

*示例：*

<img src="./Datasets/samples/1.png" alt="1" style="zoom:50%;" />

**特点：**

- 几乎没有障碍物限制飞行。
- 无人机可以自由地规划飞行路径。
- 适用于简单的监控与检查任务。

------

### 2️⃣ 半封闭空间

半封闭空间是指那些有一些结构性障碍的区域，例如铁路桥梁下方或某些设施旁边的轨道区域。由于这些区域的结构物会对无人机的飞行造成一定的干扰，需要更高精度的飞行控制与稳定性。

*示例：*

<img src="./Datasets/samples/2.png" alt="1" style="zoom:50%;" />

**特点：**

- 存在结构性障碍物，如桥梁支柱等。
- 无人机飞行路径受限，需要更精确的控制。
- 适用于结构检查和障碍物规避。

------

### 3️⃣ 密闭空间

密闭空间如隧道、地下车站等，通常环境封闭、光线不足、空间狭小，对无人机的飞行控制与稳定性提出了更高要求。在这些环境中，无人机需要借助高级的传感器和控制技术进行导航和环境适应。

*示例：隧道内部*

<img src="./Datasets/samples/3.png" alt="1" style="zoom:50%;" />

*示例：地下车站*

<img src="./Datasets/samples/4.png" alt="1" style="zoom:50%;" />

**特点：**

- 飞行路径严重受限，空间狭小。
- 光线较暗，环境数据密集。
- 适用于复杂环境中的安全检查与维护。

------

## 📜 使用说明与许可

> **仅限科研与教育用途。**  
> 如需商业使用，请提前联系数据集发布方。

- ✅ 学术产出中请引用本数据集（及相关论文）。
- ✅ 请负责任使用，并遵守当地法规与伦理要求。
- ❗ 再分发政策以项目许可声明为准。

---

## 🏫 发布单位

**先进轨道交通自主运行全国重点实验室**  
**北京交通大学**

📬 问题反馈或合作：请通过 GitHub Issues 或邮件联系 **yqin@bjtu.edu.cn**, **ftmeng@bjtu.edu.cn**

---

## ⭐ 致谢

我们衷心感谢参与数据采集、标注与整理的研究人员与工程师。  
希望 **DroneRail** 能为智能铁路相关研究的发展带来实质性促进。

---

## 📚 [References](./Paper)

> 请在适当之处引用以下出版物。参考文献按主题分组，并按年份排序（从最新到最旧）。

### 综述与系统框架

- Qin, Y., Meng, F., Zhang, Z., et al. “Autonomous UAV-based intelligent inspection framework for rail transit infrastructure: A review of technological developments.” *Journal of Beijing Jiaotong University*, vol. 49, no. 5, pp. 145–175, 2025. (in Chinese)
- Qin, Y., Zhang, Z., Yang, H., et al. “Current status and development trends of autonomous UAV intelligent inspection technology for railway infrastructure.” *Railway Signalling & Communication Engineering*, vol. 22, no. 2, pp. 1–10, 2025. (in Chinese)
- Cao, Z., Qin, Y., Jia, L., et al. “Railway intrusion detection based on machine vision: A survey, challenges, and perspectives.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 25, no. 7, pp. 6427–6448, 2024.
- Qin, Y., Shao, C., Yang, H., et al. “Key technologies of the UAV intelligent inspection system for Beijing–Shanghai high-speed railway infrastructure.” *China Railways*, no. 4, pp. 15–21, 2024. (in Chinese)

### 点云

- Geng, Y., Wang, Z., Jia, L., et al. “3DGraphSeg: A unified graph representation-based point cloud segmentation framework for full-range high-speed railway environments.” *IEEE Transactions on Industrial Informatics*, vol. 19, no. 12, pp. 11430–11443, 2023.
- Wang, Z., Geng, Y., Jia, L., et al. “Self-attentive local aggregation learning with prototype guided regularization for point cloud semantic segmentation of high-speed railways.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 24, no. 10, pp. 11157–11170, 2023.
- Geng, Y., Pan, F., Jia, L., et al. “UAV-LiDAR-based measuring framework for height and stagger of high-speed railway contact wire.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 23, no. 7, pp. 7587–7600, 2021.

### 机载边缘端

- Tong, L., Jia, L., Geng, Y., et al. “Anchor-adaptive railway track detection from unmanned aerial vehicle images.” *Computer-Aided Civil and Infrastructure Engineering*, vol. 38, no. 18, pp. 2666–2684, 2023.
- Tong, L., Wang, Z., Jia, L., et al. “TriRNet: Real-time rail recognition network for UAV-based railway inspection.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 25, no. 5, pp. 3927–3943, 2023.
- Tong, L., Wang, Z., Jia, L., et al. “Fully decoupled residual ConvNet for real-time railway scene parsing of UAV aerial images.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 23, no. 9, pp. 14806–14819, 2021.

### 泛化性

- Qin, F., Yu, C., Qin, Y., et al. “A class-added rail transit infrastructure object detection method using UAV aerial imagery based on self-ensemble masks and frequency-spatial calibration.” *Advanced Engineering Informatics*, vol. 70, art. 104137, 2026.
- Hong, Z., Yu, C., Qin, Y., et al. “FDSP-HRID: Few-shot detector with self-supervised pretraining for high-speed rail infrastructure defects.” *IEEE Transactions on Instrumentation and Measurement*, vol. 73, pp. 1–12, 2024.

### 图像增强与去噪

- Wu, Y., Qin, Y., Wang, Z., et al. “Densely pyramidal residual network for UAV-based railway images dehazing.” *Neurocomputing*, vol. 371, pp. 124–136, 2020.

### 环境风险隐患

- Meng, F., Qin, Y., Wu, Y., et al. “Automatic risk level evaluation system for potential environmental hazards along high-speed railroad using UAV aerial photograph.” *Expert Systems with Applications*, vol. 277, art. 127257, 2025.
- Meng, F., Qin, Y., Wu, Y., et al. “SRLF: Sparse Representation Learning Framework for Railroad Surrounding Potential Risk Perception Using UAV Imagery.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 26, no. 12, pp. 22076–22093, 2025.
- Wu, Y., Zhao, Z., Chen, P., et al. “Hybrid learning architecture for high-speed railroad scene parsing and potential safety hazard evaluation of UAV images.” *Measurement*, vol. 239, art. 115504, 2025.
- Meng, F., Qin, Y., Cui, J., et al. “Unknown risk detection in external environment of railroad using UAV images.” *Acta Aeronautica et Astronautica Sinica*, vol. 46, no. 11, 2025. (in Chinese)
- Zhao, Z., Qin, Y., Qian, Y., et al. “Automatic potential safety hazard evaluation system for environment around high-speed railroad using hybrid U-shape learning architecture.” *IEEE Transactions on Intelligent Transportation Systems*, 2024.
- Wu, Y., Meng, F., Qin, Y., et al. “UAV imagery based potential safety hazard evaluation for high-speed railroad using real-time instance segmentation.” *Advanced Engineering Informatics*, vol. 55, art. 101819, 2023.

### 接触网供电设施

- Meng, F., Qin, Y., Wu, Y., et al. “A subtle defect recognition method for catenary fastener in high-speed railroad using destruction and reconstruction learning.” *Advanced Engineering Informatics*, vol. 60, art. 102393, 2024.
- Wu, Y., Meng, F., Qin, Y., et al. “Automated anomaly detection of catenary split pins using unsupervised learning.” *Automation in Construction*, vol. 165, art. 105589, 2024.
- Wu, Y., Qin, Y., Qian, Y., et al. “Automatic detection of arbitrarily oriented fastener defect in high-speed railway.” *Automation in Construction*, vol. 131, art. 103913, 2021.
- Liu J, Wang Z, Wu Y, et al. "An improved faster R-CNN for UAV-based catenary support device inspection." International Journal of Software Engineering and Knowledge Engineering, vol. 30 no. 7, 941-959, 2020.

### 钢架桥

- Xu, T., Wu, Y., Qin, Y., et al. “Automatic steel girder inspection system for high-speed railway bridge using hybrid learning framework.” *Computer-Aided Civil and Infrastructure Engineering*, vol. 40, no. 11, pp. 1508–1527, 2025.
- Wu, Y., Xu, T., Qin, Y., et al. “AirboardNet: A UAV onboard girder inspection approach for high-speed railroad bridge using multi-task knowledge distillation.” *Advanced Engineering Informatics*, vol. 67, art. 103544, 2025.
- Mu, Z., Qin, Y., Yu, C., et al. “Adaptive cropping shallow attention network for defect detection of bridge girder steel using unmanned aerial vehicle images.” *Journal of Zhejiang University-SCIENCE A*, vol. 24, no. 3, pp. 243–256, 2023.

### 轨道

- Wu, Y., Chen, P., Qin, Y., et al. “Automatic railroad track components inspection using hybrid deep learning framework.” *IEEE Transactions on Instrumentation and Measurement*, vol. 72, pp. 1–15, 2023.
- Wu, Y., Qin, Y., Qian, Y., et al. “Hybrid deep learning architecture for rail surface segmentation and surface defect detection.” *Computer-Aided Civil and Infrastructure Engineering*, vol. 37, no. 2, pp. 227–244, 2022.
- Wu, Y., Qin, Y., Wang, Z., et al. “A UAV-based visual inspection method for rail surface defects.” *Applied Sciences*, vol. 8, no. 7, art. 1028, 2018.

### 声屏障

- Cui, J., Qin, Y., Wu, Y., et al. “Skip connection YOLO architecture for noise barrier defect detection using UAV-based images in high-speed railway.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 24, no. 11, pp. 12180–12195, 2023.

---

<div align="center">
  <sub>Made with ⭐ for railway vision & perception research.</sub>
</div>
