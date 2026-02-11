<div align="center" style="max-width:900px; margin:0 auto; border:3px solid #111; border-radius:16px; overflow:hidden;">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=300&section=header&text=DroneRail%20Dataset%20%F0%9F%9A%84&fontSize=55&fontAlignY=35&desc=A%20Comprehensive%20Multi-Modal%20UAV%20Inspection%20Dataset%20for%20Railroad%20Infrastructure&descAlignY=60&descSize=20&fontColor=ffffff"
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
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=900&center=true&vCenter=true&width=600&lines=UAV+Inspection+%7C+Multi-Modal+%7C+Railroad+Infrastructure;UAV+Inspection+%7C+Multi-Modal+%7C+Railroad+Infrastructure;UAV+Inspection+%7C+Multi-Modal+%7C+Railroad+Infrastructure" alt="Typing SVG" />
</p>
<p align="center">
  <img alt="status" src="https://img.shields.io/badge/status-public%20release-00d084?style=for-the-badge"/>
  <img alt="modalities" src="https://img.shields.io/badge/modalities-RGB%20%7C%20IR%20%7C%20LiDAR-6a5acd?style=for-the-badge"/>
  <img alt="license" src="https://img.shields.io/badge/license-research%20only-1f6feb?style=for-the-badge"/>
</p>
<p align="center">
  <b>Language:</b>
  <a href="./README.md">English</a>
  ·
  <a href="./README_CN.md">中文</a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&height=2&section=footer" alt="divider"/>
</p>

## 🧭 Table of Contents

- [⚡ Highlights](#-highlights)
- [📌 Dataset Overview](#-dataset-overview)
- [🚆 Railway Types Covered](#-railway-types-covered)
- [🧩 Specialization Coverage](#-specialization-coverage)
- [🏗️ Scenes & Target Objects](#️-scenes--target-objects)
- [📷 Multi-Modal Data Types](#-multi-modal-data-types)
- [🌦️ Diversity & Real-World Conditions](#️-diversity--real-world-conditions)
- [📊 Dataset Scale](#-dataset-scale)
- [🧠 Research Directions](#-potential-research-directions)
- [📂 Dataset Organization](#-dataset-organization)
- [🏞️ Scene Types and Typical Examples](#-scene-types-and-typical-examples)
- [📜 Usage & Licensing](#-usage-instructions--licensing)
- [🏫 Released By](#-released-by)
- [⭐ Acknowledgements](#-acknowledgements)
- [📚 References](#-references)

---

## ⚡ Highlights

> **Why DroneRail?** This dataset is built for *real-world UAV railway inspection* at scale — with **multi-modal signals**, **diverse environments**, and **rich targets**.

| 🔥 Feature | What it means |
|---|---|
| **Multi-modal** | RGB / Infrared / LiDAR aligned in time & space |
| **Multi-scene** | Stations, tunnels, bridges, track sections, noise barriers, surroundings |
| **Multi-task friendly** | Detection · segmentation · defect analysis · 3D perception |
| **In-the-wild diversity** | Seasons, weather, lighting, viewpoints, and complex backgrounds |

---

## 📌 Dataset Overview

> **DroneRail** is a large-scale, multi-modal dataset designed for intelligent railway infrastructure inspection using UAV (Unmanned Aerial Vehicle) technology. It supports research in **computer vision**, **3D perception**, **multi-modal fusion**, and **smart maintenance**.

<details>
<summary><b>🔎 What problems does DroneRail target?</b> (click to expand)</summary>

- Automated inspection and condition monitoring
- Robust recognition across changing weather/lighting
- High-precision 3D measurement and perception
- Multi-modal alignment and fusion for reliability
- Digital-twin-ready scene understanding
</details>


## 🚆 Railway Types Covered

- 🚄 **High-speed rail**
- 🚂 **Conventional rail**
- 📦 **Freight rail**
- 🚇 **Urban rail**

---

## 🧩 Specialization Coverage

- 🛤️ **Track engineering**
- 🚦 **Signal and electrical systems**
- ⚡ **Power supply system**

---

## 🏗️ Scenes & Target Objects

### Key Infrastructure and Scene Types

- **Stations** (interior / exterior)
- **Tunnels** (interior / exterior)
- **Track sections**
- **Bridges** (top / side / underside)
- **Noise barriers**
- **Overhead catenary system**
- **Transmission towers**
- **Railroad surroundings and environment**

<details>
<summary><b>🧱 Why scene variety matters</b> (click to expand)</summary>

Scene diversity reduces overfitting and improves deployment reliability:
- Illumination shifts (backlight, overcast, low-light)
- Scale changes (far-to-near object sizes)
- Occlusions (vegetation, infrastructure clutter)
- Background ambiguity (urban vs. rural tracks)
</details>

## 📷 Multi-Modal Data Types

> **Synchronized across time and space** to enable multi-modal fusion and robust perception.

- 🖼️ **Visible light images (RGB)**
- 🌡️ **Infrared thermal images (IR)**
- ☁️ **LiDAR point clouds**

---

## 🌦️ Diversity & Real-World Conditions

### ✅ Seasonal variations
- Spring · Summer · Autumn · Winter

### ✅ Weather conditions
- Sunny · Cloudy · Rainy · Snowy

### ✅ Lighting conditions
- Day · Night · Dusk · Dawn · Overcast · Backlight · Low light · High contrast

### ✅ Viewpoints
- Different camera heights, angles, distances

---

## 📊 Dataset Scale

| Metric | Scale |
|---|---:|
| **Total images** | **3,000,000+** |
| **LiDAR storage** | **5 TB+** |
| **Sample data** | See the `samples/` folder |

> 🧊 **Note:** Storage & IO can be the bottleneck. For training pipelines, consider sharding and streaming.

---

## 🧠 Potential Research Directions

- Object detection and recognition  
- Semantic segmentation and instance segmentation  
- Defect detection and condition monitoring  
- 3D reconstruction and point cloud understanding  
- Multi-modal perception and data fusion  
- Intelligent inspection and predictive maintenance  
- Railway scene understanding and digital twin development  

---

## 📂 Dataset Organization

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

## 🏞️ Scene Types and Typical Examples

In UAV railroad infrastructure inspection, the type of environment plays a significant role in flight control, data collection, and analysis. Based on the openness of the space, the environments can be categorized into **open spaces**, **semi-enclosed spaces**, and **closed spaces**. Each type of scene presents its own unique challenges and requirements, which are explained below:

### 1️⃣ **Open Spaces**

Open spaces refer to areas with minimal obstacles, such as railway tracks, roads, or open bridges. These environments allow UAVs to fly freely with open paths, making them suitable for basic monitoring and inspection tasks.

*Example:* 

<img src="./Datasets/samples/1-ENG.png" alt="1" style="zoom:50%;" />

**Features:**

- Minimal obstructions, allowing free UAV navigation.
- UAVs can easily plan their flight paths.
- Suitable for basic monitoring and inspection tasks.

------

### 2️⃣ **Semi-Enclosed Spaces**

Semi-enclosed spaces are areas with moderate obstacles, such as beneath railway bridges or around certain track infrastructures. These environments require enhanced UAV control due to the potential interference from structures and other objects, making more precise navigation necessary.

*Example:* 

<img src="./Datasets/samples/2-ENG.png" alt="1" style="zoom:50%;" />

**Features:**

- Presence of structural obstacles, such as bridge supports.
- Requires more precise flight control.
- Suitable for detailed structural inspections.

------

### 3️⃣ **Closed Spaces**

Closed spaces, such as tunnels and underground stations, present the greatest challenges to UAVs due to restricted flight paths, limited lighting, and challenging environmental conditions. These spaces require advanced UAV capabilities for navigation and environmental adaptation.

*Example: interior of tunnel*

<img src="./Datasets/samples/3-ENG.png" alt="1" style="zoom:50%;" />

*Example: underground station*

<img src="./Datasets/samples/4-ENG.png" alt="1" style="zoom:50%;" />

**Features:**

- Severely restricted flight paths and confined spaces.
- Low light and possibly high-density environmental data.
- Critical for safety checks in confined environments.

------

## 📜 Usage Instructions & Licensing

> **Research & education only.**  
> For commercial use, please contact the dataset publishers in advance.

- ✅ Cite the dataset (and related papers) in academic outputs.
- ✅ Use responsibly and comply with local regulations and ethics.
- ❗ Redistribution policies follow the project’s license statement.

---

## 🏫 Released By

**State Key Laboratory of Advanced Rail Autonomous Operation**  
**Beijing Jiaotong University**

📬 For issues or collaboration: GitHub Issues or email **yqin@bjtu.edu.cn**, **ftmeng@bjtu.edu.cn**

---

## ⭐ Acknowledgements

We would like to express our gratitude to the researchers and engineers who contributed to data collection, annotation, and organization.  
We hope **DroneRail** can significantly contribute to the advancement of intelligent railway research.

---

## 📚 [References](./Paper)

> Please cite the following publications as appropriate. References are grouped by topic and sorted by year (newest to oldest).

### Surveys and Frameworks

- Qin, Y., Meng, F., Zhang, Z., et al. “Autonomous UAV-based intelligent inspection framework for rail transit infrastructure: A review of technological developments.” *Journal of Beijing Jiaotong University*, vol. 49, no. 5, pp. 145–175, 2025. (in Chinese)
- Qin, Y., Zhang, Z., Yang, H., et al. “Current status and development trends of autonomous UAV intelligent inspection technology for railway infrastructure.” *Railway Signalling & Communication Engineering*, vol. 22, no. 2, pp. 1–10, 2025. (in Chinese)
- Cao, Z., Qin, Y., Jia, L., et al. “Railway intrusion detection based on machine vision: A survey, challenges, and perspectives.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 25, no. 7, pp. 6427–6448, 2024.
- Qin, Y., Shao, C., Yang, H., et al. “Key technologies of the UAV intelligent inspection system for Beijing–Shanghai high-speed railway infrastructure.” *China Railways*, no. 4, pp. 15–21, 2024. (in Chinese)

### Point Clouds

- Geng, Y., Wang, Z., Jia, L., et al. “3DGraphSeg: A unified graph representation-based point cloud segmentation framework for full-range high-speed railway environments.” *IEEE Transactions on Industrial Informatics*, vol. 19, no. 12, pp. 11430–11443, 2023.
- Wang, Z., Geng, Y., Jia, L., et al. “Self-attentive local aggregation learning with prototype guided regularization for point cloud semantic segmentation of high-speed railways.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 24, no. 10, pp. 11157–11170, 2023.
- Geng, Y., Pan, F., Jia, L., et al. “UAV-LiDAR-based measuring framework for height and stagger of high-speed railway contact wire.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 23, no. 7, pp. 7587–7600, 2021.

### Edge-side (Onboard / Edge Computing)

- Tong, L., Jia, L., Geng, Y., et al. “Anchor-adaptive railway track detection from unmanned aerial vehicle images.” *Computer-Aided Civil and Infrastructure Engineering*, vol. 38, no. 18, pp. 2666–2684, 2023.
- Tong, L., Wang, Z., Jia, L., et al. “TriRNet: Real-time rail recognition network for UAV-based railway inspection.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 25, no. 5, pp. 3927–3943, 2023.
- Tong, L., Wang, Z., Jia, L., et al. “Fully decoupled residual ConvNet for real-time railway scene parsing of UAV aerial images.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 23, no. 9, pp. 14806–14819, 2021.

### Generalization

- Qin, F., Yu, C., Qin, Y., et al. “A class-added rail transit infrastructure object detection method using UAV aerial imagery based on self-ensemble masks and frequency-spatial calibration.” *Advanced Engineering Informatics*, vol. 70, art. 104137, 2026.
- Hong, Z., Yu, C., Qin, Y., et al. “FDSP-HRID: Few-shot detector with self-supervised pretraining for high-speed rail infrastructure defects.” *IEEE Transactions on Instrumentation and Measurement*, vol. 73, pp. 1–12, 2024.

### Image Enhancement and Denoising

- Wu, Y., Qin, Y., Wang, Z., et al. “Densely pyramidal residual network for UAV-based railway images dehazing.” *Neurocomputing*, vol. 371, pp. 124–136, 2020.

### Environmental Hazards

- Meng, F., Qin, Y., Wu, Y., et al. “Automatic risk level evaluation system for potential environmental hazards along high-speed railroad using UAV aerial photograph.” *Expert Systems with Applications*, vol. 277, art. 127257, 2025.
- Meng, F., Qin, Y., Wu, Y., et al. “SRLF: Sparse Representation Learning Framework for Railroad Surrounding Potential Risk Perception Using UAV Imagery.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 26, no. 12, pp. 22076–22093, 2025.
- Wu, Y., Zhao, Z., Chen, P., et al. “Hybrid learning architecture for high-speed railroad scene parsing and potential safety hazard evaluation of UAV images.” *Measurement*, vol. 239, art. 115504, 2025.
- Meng, F., Qin, Y., Cui, J., et al. “Unknown risk detection in external environment of railroad using UAV images.” *Acta Aeronautica et Astronautica Sinica*, vol. 46, no. 11, 2025. (in Chinese)
- Zhao, Z., Qin, Y., Qian, Y., et al. “Automatic potential safety hazard evaluation system for environment around high-speed railroad using hybrid U-shape learning architecture.” *IEEE Transactions on Intelligent Transportation Systems*, 2024.
- Wu, Y., Meng, F., Qin, Y., et al. “UAV imagery based potential safety hazard evaluation for high-speed railroad using real-time instance segmentation.” *Advanced Engineering Informatics*, vol. 55, art. 101819, 2023.

### Power Supply Equipment

- Meng, F., Qin, Y., Wu, Y., et al. “A subtle defect recognition method for catenary fastener in high-speed railroad using destruction and reconstruction learning.” *Advanced Engineering Informatics*, vol. 60, art. 102393, 2024.
- Wu, Y., Meng, F., Qin, Y., et al. “Automated anomaly detection of catenary split pins using unsupervised learning.” *Automation in Construction*, vol. 165, art. 105589, 2024.
- Wu, Y., Qin, Y., Qian, Y., et al. “Automatic detection of arbitrarily oriented fastener defect in high-speed railway.” *Automation in Construction*, vol. 131, art. 103913, 2021.
- Liu J, Wang Z, Wu Y, et al. "An improved faster R-CNN for UAV-based catenary support device inspection." International Journal of Software Engineering and Knowledge Engineering, vol. 30 no. 7, 941-959, 2020.

### Steel Girder Bridges

- Xu, T., Wu, Y., Qin, Y., et al. “Automatic steel girder inspection system for high-speed railway bridge using hybrid learning framework.” *Computer-Aided Civil and Infrastructure Engineering*, vol. 40, no. 11, pp. 1508–1527, 2025.
- Wu, Y., Xu, T., Qin, Y., et al. “AirboardNet: A UAV onboard girder inspection approach for high-speed railroad bridge using multi-task knowledge distillation.” *Advanced Engineering Informatics*, vol. 67, art. 103544, 2025.
- Mu, Z., Qin, Y., Yu, C., et al. “Adaptive cropping shallow attention network for defect detection of bridge girder steel using unmanned aerial vehicle images.” *Journal of Zhejiang University-SCIENCE A*, vol. 24, no. 3, pp. 243–256, 2023.

### Track (Railroad)

- Wu, Y., Chen, P., Qin, Y., et al. “Automatic railroad track components inspection using hybrid deep learning framework.” *IEEE Transactions on Instrumentation and Measurement*, vol. 72, pp. 1–15, 2023.
- Wu, Y., Qin, Y., Qian, Y., et al. “Hybrid deep learning architecture for rail surface segmentation and surface defect detection.” *Computer-Aided Civil and Infrastructure Engineering*, vol. 37, no. 2, pp. 227–244, 2022.
- Wu, Y., Qin, Y., Wang, Z., et al. “A UAV-based visual inspection method for rail surface defects.” *Applied Sciences*, vol. 8, no. 7, art. 1028, 2018.

### Noise Barriers

- Cui, J., Qin, Y., Wu, Y., et al. “Skip connection YOLO architecture for noise barrier defect detection using UAV-based images in high-speed railway.” *IEEE Transactions on Intelligent Transportation Systems*, vol. 24, no. 11, pp. 12180–12195, 2023.

---

<div align="center">
  <sub>Made with ⭐ for railway vision & perception research.</sub>
</div>
