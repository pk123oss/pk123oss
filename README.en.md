<div align="center">
  <a href="https://github.com/pk123oss">
    <img src="https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-Switch-334155?style=for-the-badge" alt="简体中文" />
  </a>
  <a href="https://github.com/pk123oss/pk123oss/blob/main/README.en.md">
    <img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7_English-Current-0EA5E9?style=for-the-badge" alt="English" />
  </a>
  <a href="https://github.com/pk123oss/pk123oss/blob/main/README.yue.md">
    <img src="https://img.shields.io/badge/%F0%9F%87%AD%F0%9F%87%B0_%E7%B2%B5%E8%AA%9E_%2F_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E5%88%87%E6%8F%9B-334155?style=for-the-badge" alt="粵語 / 繁體中文" />
  </a>
</div>

<br />

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:060E1A,50:132A46,100:1E4E68&height=205&section=header&text=Hi%2C%20I'm%20Kai%20Pan%20(pkinter)%20%F0%9F%91%8B&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=Algorithm%20Engineer%20%7C%20LLM%20Distillation%20%26%20Agents%20%C2%B7%20Multimodal%20AI%20%C2%B7%20Edge%20Vision&descAlignY=62&descSize=15&animation=fadeIn" width="100%" />
</div>

<div align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&multiline=false&width=800&lines=Algorithm+Engineer+%40+Shenzhen+%7C+UCAS+SIAT+%26+SAU+Alumni;32B%E2%86%927B+LLM+Distillation+%C2%B7+LangGraph+Agents+%C2%B7+Multimodal+Fusion+%C2%B7+3D+Medical+AI;End-to-End+AI+Systems%3A+Data+%E2%86%92+Training+%26+Quantization+%E2%86%92+Edge+%2F+Local+Deployment" alt="Typing SVG" />
  </a>
</div>

<p align="center">
  <a href="mailto:1928635626@qq.com">
    <img src="https://img.shields.io/badge/Email-1928635626%40qq.com-0EA5E9?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Location-Shenzhen%2C%20China-1E293B?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location" />
  <a href="https://github.com/pk123oss?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-10-334155?style=for-the-badge&logo=github&logoColor=white" alt="Repos" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=pk123oss&style=for-the-badge&color=0F766E&label=PROFILE+VIEWS" alt="Profile Views" />
</p>

---

### 🧑‍💻 About Me

> Currently an **Algorithm Engineer at Shenzhen Guoguan Intelligence Co., Ltd.** I hold a B.Eng. in **Computer Science and Technology** from **Shenyang Aerospace University (SAU)** and completed a joint undergraduate program in **Computer Control and Engineering** at **SIAT, University of Chinese Academy of Sciences (UCAS)**. My work spans **LLM Distillation & Agentic Workflows (`LoRA / White-Box Distillation / LangGraph / RAG`), Multimodal Learning, 3D Medical Imaging, and Edge Computer Vision**, delivering end-to-end systems from model architecture and GPU distillation to low-latency local/production deployment.

- 🧠 **LLM Compression & Agents**: Experienced in `96GB` server `32B → 7B` white-box distillation & `LoRA` fine-tuning, `4.36 GiB GGUF Q4_K_M` on-premise deployment (`8GB` VRAM), `LangGraph` multi-agent state graphs, enterprise `FastGPT / Dify` RAG (40+ universities, 2,000+ peak DAU), and **28-layer Transformer white-box forward inspection**.
- 🔬 **Multimodal & Embodied Sensing**: Built production audio/facial/eye-tracking fusion pipelines (VAD-aware & gated attention, plugin-based concurrent extractors) and a real-time **Camera Pose + ESP32-C3 50Hz BLE IMU** sports AI workstation.
- 🏥 **3D Medical AI & Industrial CV**: Designed dual-stream `3D NIfTI CT + Radiomics` networks (`AUC 1.000`) and deployed all-weather pixel-level railway segmentation & intrusion alert systems alongside industrial robot AIOps platforms.
- 🏸 **Beyond Code**: Men's Singles Badminton Runner-up at UCAS SIAT — turning competitive badminton insights into open-source embodied AI tools.

---

### 🌟 Top 4 Flagship Works

#### 01｜⚖️ Law Firm Legal Service Agent & 28-Layer White-Box Transformer Inspector
> **Cloud-Distilled, Edge-Deployed Legal Agent**: Distilled `32B → 7B` and fine-tuned `LoRA-v4` on a **96GB RTX PRO 6000 Blackwell** server, quantized to **4.36 GiB (`GGUF Q4_K_M`)** for 100% air-gapped **8GB VRAM** on-premise deployment. Integrates **RAG statute citation tracing, LangGraph contract auditing, a 3-portal Client/Lawyer/Admin human-in-the-loop suite**, and a live **28-Layer Transformer GGUF White-Box Inspector**.

<div align="center">
  <a href="https://github.com/pk123oss/law-firm-legal-agent">
    <img src="./assets/fig1-legal-agent.jpg" alt="Fig.1 Law Firm Legal Agent & 28-Layer White-Box Transformer" width="100%" />
  </a>
</div>

<table width="100%">
  <tr>
    <td align="center" width="25%"><b>4.36 GiB VRAM</b><br/><sub>Runs on 8GB Local GPUs<br/>100% On-Prem Data Privacy</sub></td>
    <td align="center" width="25%"><b>0.5942 / 1.81</b><br/><sub>Best Val Loss & PPL (8-Model Ablation)<br/>Throughput: <code>83.7 tok/s</code></sub></td>
    <td align="center" width="25%"><b>45.1% (+78%)</b><br/><sub>Statute Citation Recall<br/>32B→7B White-Box Distillation</sub></td>
    <td align="center" width="25%"><b>28-Layer Inspector</b><br/><sub>GGUF Forward Pass + 3D Attention<br/>3,584-d Hidden State Tracing</sub></td>
  </tr>
</table>

<p>
  <a href="https://github.com/pk123oss/law-firm-legal-agent"><img src="https://img.shields.io/badge/%F0%9F%93%82_Repository-law--firm--legal--agent-F59E0B?style=flat-square&logo=github&logoColor=black" alt="Repo" /></a>
  <a href="https://github.com/pk123oss/law-firm-legal-agent/blob/main/docs/demo/walkthrough.mp4"><img src="https://img.shields.io/badge/%F0%9F%8E%AC_Walkthrough_Video-Watch_Demo-0EA5E9?style=flat-square" alt="Demo" /></a>
  <img src="https://img.shields.io/badge/Stack-Python_%C2%B7_FastAPI_%C2%B7_Vue_3.5_%C2%B7_LangGraph_%C2%B7_Ollama_%C2%B7_GGUF-1E293B?style=flat-square" alt="Stack" />
</p>

---

#### 02｜🏸 Motion Studio Pro — Vision Pose + BLE IMU Multimodal Badminton AI Workstation
> **Embodied Sports AI Workstation**: Fuses real-time **multi-engine camera skeletal pose estimation (up to 133 whole-body keypoints)** with racket-mounted **ESP32-C3 + MPU6050 50Hz BLE 6-axis inertial telemetry** in one local Vue 3 + FastAPI studio — covering **synchronized acquisition → PyTorch multimodal training → 1.6s sliding-window stroke inference** across 7 badminton strokes.

<div align="center">
  <a href="https://github.com/pk123oss/badminton-motion-studio">
    <img src="./assets/fig2-badminton-ai.jpg" alt="Fig.2 Vision-IMU Multimodal Badminton Motion AI Workstation" width="100%" />
  </a>
</div>

<table width="100%">
  <tr>
    <td align="center" width="25%"><b>4 Hot-Swap Pose Engines</b><br/><sub>YOLO-Pose · MediaPipe<br/>RTMPose-26 · RTMW-133</sub></td>
    <td align="center" width="25%"><b>50 Hz 6-Axis BLE</b><br/><sub>20-Byte ESP32-C3 Packets<br/>Auto-Reconnect & Zero-Cal</sub></td>
    <td align="center" width="25%"><b>3-Modality Training</b><br/><sub>Vision / IMU / Fused MLP<br/>One-Click Weight Deployment</sub></td>
    <td align="center" width="25%"><b>1.6s Live Inference</b><br/><sub>Top-4 Probabilities & Joint HUD<br/>100% Local Loopback Privacy</sub></td>
  </tr>
</table>

<p>
  <a href="https://github.com/pk123oss/badminton-motion-studio"><img src="https://img.shields.io/badge/%F0%9F%93%82_Repository-badminton--motion--studio-10B981?style=flat-square&logo=github&logoColor=black" alt="Repo" /></a>
  <img src="https://img.shields.io/badge/Stack-PyTorch_%C2%B7_FastAPI_%C2%B7_Vue_3_%C2%B7_ESP32--C3_C%2B%2B_%C2%B7_Bleak_WebSocket-1E293B?style=flat-square" alt="Stack" />
</p>

---

#### 03｜🫁 Dual-Stream 3D CT & Radiomics Pulmonary Nodule Classification System
> **3D Medical Multimodal Deep Learning**: Combines a **4-stage 3D CNN volumetric branch (`64×64×64 NIfTI CT → 8,192-d spatial tensor`)** with a **structured Radiomics MLP branch (`128-d embedding`)** for lung nodule invasiveness prediction, introducing custom `StableBatchNorm3D / 1D` modules to stabilize small-batch 3D volumetric training.

<div align="center">
  <a href="https://github.com/pk123oss/Lung-Nodule-Classification-Project">
    <img src="./assets/fig3-lung-nodule.jpg" alt="Fig.3 Dual-Stream 3D CT & Radiomics Pulmonary Nodule Classification" width="100%" />
  </a>
</div>

<table width="100%">
  <tr>
    <td align="center" width="25%"><b>AUC 1.0000</b><br/><sub>Validation ROC-AUC<br/>High Clinical Separability</sub></td>
    <td align="center" width="25%"><b>99.63% / 0.9963</b><br/><sub>Val Accuracy & Val F1<br/>Val Loss down to <code>0.0087</code></sub></td>
    <td align="center" width="25%"><b>99.26% / 100%</b><br/><sub>Precision & Recall<br/>Zero False-Negative Recall</sub></td>
    <td align="center" width="25%"><b>8,320-d Dual Fusion</b><br/><sub>3D Voxel Aug + StableBN3D<br/>6-Panel Training Analytics</sub></td>
  </tr>
</table>

<p>
  <a href="https://github.com/pk123oss/Lung-Nodule-Classification-Project"><img src="https://img.shields.io/badge/%F0%9F%93%82_Repository-Lung--Nodule--Classification-38BDF8?style=flat-square&logo=github&logoColor=black" alt="Repo" /></a>
  <img src="https://img.shields.io/badge/Stack-PyTorch_3D_CNN_%C2%B7_NiBabel_NIfTI_%C2%B7_Radiomics_%C2%B7_scikit--learn-1E293B?style=flat-square" alt="Stack" />
</p>

---

#### 04｜🚆 All-Weather Pixel-Level Railway Segmentation & Edge Intrusion Detection
> **Industrial Edge Computer Vision**: Built a **22,000+ image pixel-level railway mask dataset** spanning glare, low-light, rain, snow, and night conditions. Pairs **YOLOv8 / YOLO11 track segmentation with 6-class obstacle detection** (`person, obstacle, animal, vehicle, motor_bicycle, train`) for millisecond edge alerting in mining and rail operations.

<div align="center">
  <a href="https://github.com/pk123oss/RailWay_Detect">
    <img src="./assets/fig4-railway-cv.jpg" alt="Fig.4 All-Weather Pixel-Level Railway Segmentation & Edge Intrusion AI" width="100%" />
  </a>
</div>

<table width="100%">
  <tr>
    <td align="center" width="25%"><b>22,000+ Images</b><br/><sub>Rain / Snow / Night / Glare<br/>Pixel-Level Track Mask Labels</sub></td>
    <td align="center" width="25%"><b>94%+ Accuracy</b><br/><sub><b>80%+</b> in Extreme Night Scenes<br/>Obstacle mAP50: <code>97.8%</code></sub></td>
    <td align="center" width="25%"><b>2.9 ms GPU Inference</b><br/><sub>Ultra-Low Latency per Frame<br/>Edge & Low-Compute Ready</sub></td>
    <td align="center" width="25%"><b>180+ Field Detections</b><br/><sub>Deployed in Mining/Rail Sites<br/>20+ Personnel Safety Alerts</sub></td>
  </tr>
</table>

<p>
  <a href="https://github.com/pk123oss/RailWay_Detect"><img src="https://img.shields.io/badge/%F0%9F%93%82_Repository-RailWay__Detect-FB7185?style=flat-square&logo=github&logoColor=black" alt="Repo" /></a>
  <img src="https://img.shields.io/badge/Stack-YOLOv8_%2F_YOLO11--Seg_%C2%B7_PyTorch_%C2%B7_OpenCV_%C2%B7_Edge_Inference-1E293B?style=flat-square" alt="Stack" />
</p>

---

### 💼 Experience & Education

#### Work Experience
| Period | Company | Role | Key Production Deliverables |
| :--- | :--- | :--- | :--- |
| **2026.06 - Present** | **Shenzhen Guoguan Intelligence Co., Ltd.** | **Algorithm Engineer**<br><sub>Multimodal Core Algorithms</sub> | • **Psychological Multimodal Fusion** (deployed across Haidian District, Yunnan Border Inspection & 20+ Shenzhen schools): VAD-aware attention, gated attention & modal dropout across audio/facial/eye-tracking streams.<br>• **Plugin-Based Concurrent Extraction Pipeline**: Unified face/audio/pose extractors with intra-sample thread-pool decoding, self-supervised caching, cross-process model mutex locks & GPU cache cleanup. |
| **2025.04 - 2026.06** | **Shenzhen Borco System Co., Ltd.** | **AI Data Engineer**<br><sub>LLM Deployment & Industrial Big Data</sub> | • **Industrial Big Data AIOps Platform** (deployed at Tsinghua & Tianjin University): Real-time robot telemetry feature extraction and neural-network fault prediction & root-cause diagnosis.<br>• **University AI Q&A Platform** ([<kbd>LLM_app</kbd>](https://github.com/pk123oss/LLM_app), 40+ universities, **2,000+ peak DAU**): Enterprise private RAG & verifier workflows built on `FastGPT + Dify + Qwen`. |

#### Additional Research & Quantitative Systems
- 📈 **[Deep Learning & LLM Sentiment Quantitative Stock Selection](https://github.com/pk123oss/Quantitative-trading-analysis-platform-based-on-deep-learning-public-opinion-detection)**: 7-layer DNN on 55 high-frequency factors + Dynamic LSTM + Dify live research/news analysis, achieving **25.5% annualized excess return** (`hf18`) out-of-sample on ChiNext & CSI 1000.
- 🔥 **Smoke/Fire Pixel Segmentation & Spread Forecasting**: YOLOv8 detection (**89% / 100%** precision at 0.50/0.90 thresholds) + dynamic gradient masks + CNN-LSTM temporal spread prediction.

#### Education
- 🎓 **Shenzhen Institute of Advanced Technology (SIAT), UCAS** — Computer Control and Engineering (Joint Undergraduate Program · 2022.09 - 2024.08)
- 🎓 **Shenyang Aerospace University (SAU)** — B.Eng. in Computer Science and Technology (2020.09 - 2024.07)

---

### 🧰 Tech Stack

<div align="center">

| Domain | Core Technologies & Tools |
| :--- | :--- |
| **LLM Compression & Agents** | ![LangGraph](https://img.shields.io/badge/LangGraph-1B2A4A?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama%20%2F%20GGUF-0F172A?style=flat-square) ![Dify](https://img.shields.io/badge/Dify-1677FF?style=flat-square) ![FastGPT](https://img.shields.io/badge/FastGPT-0EA5E9?style=flat-square) `32B→7B Distillation` `LoRA / SFT` `Citation-Grounded RAG` |
| **Deep Learning & Multimodal CV** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Transformer](https://img.shields.io/badge/Transformer-FF6F00?style=flat-square&logo=huggingface&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLOv8%20%2F%2011-00FFFF?style=flat-square&logo=yolo&logoColor=black) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) `3D CNN / StableBN3D` `RTMPose / RTMW` `AMP / TF32` |
| **Full-Stack & Edge Hardware** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Vue3](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![CPP](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32--C3%20BLE%20IMU-E7352C?style=flat-square&logo=espressif&logoColor=white) `Cross-Process Mutex` `SSE / WebSocket` |
| **Data Science & Statistical ML** | ![sklearn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) `Clustering / PCA` `p-value Testing` `Random Forest / Quant Alpha Factors` |

</div>

---

### 📊 GitHub Overview & Honors

<div align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=pk123oss&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=38BDF8&text_color=E2E8F0" alt="GitHub Stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pk123oss&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&text_color=E2E8F0" alt="Top Languages" />
</div>

- 🥈 **Lanqiao Cup National Software & IT Contest (C++)** — Provincial 2nd Prize (Top 15%)
- 🎖️ **University of Chinese Academy of Sciences (UCAS)** — 2023/2024 Personal Development Scholarship (Top 4%)
- 🏅 **Huawei AI Model Developer Competition** — Regional Top 10 (Score: 97.38)
- 🎓 **Shenyang Aerospace University** — University Scholarship (Top 20%)
- 🏸 **UCAS SIAT** — 2nd Place, Men's Singles Badminton

---

### 📬 Contact

Open to opportunities and collaborations in **LLM Distillation & Agents, Multimodal AI, 3D Medical Imaging, and Edge Deployment**!

- 📧 **Email**: [1928635626@qq.com](mailto:1928635626@qq.com)
- 🐙 **GitHub**: [https://github.com/pk123oss](https://github.com/pk123oss)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E4E68,50:132A46,100:060E1A&height=110&section=footer" width="100%" />
</div>
