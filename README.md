# Sparsh Agarwal

**Robotics & Artificial Intelligence Undergraduate | Autonomous Systems · Embodied AI · Edge & LLM Inference**

I build end-to-end intelligent systems spanning autonomous mobile robotics, simulation-to-hardware control, vision-language-action (VLA) models, quantized edge vision, biosignal processing, and memory-augmented local LLM agents.

[LinkedIn](https://www.linkedin.com/in/sparsh-agarwal-4b443b304/) · [GitHub](https://github.com/sparsh0106) · [Email](mailto:sparshagarwal0106@gmail.com)

---

## Education

- **B.E. in Robotics and Artificial Intelligence**, Thapar Institute of Engineering and Technology — *Expected June 2027* · **CGPA: 8.21/10**
- **B.S. in Programming and Data Science**, Indian Institute of Technology Madras — *Expected June 2028*

---

## Research & Publications

### VLA-CoT: Chain-of-Thought Vision–Language–Action for Robotic Manipulation
**IHCI 2026 · Accepted, Oral Presentation · Ningbo, China** · [Repository](https://github.com/sparsh0106/VLAs)

- Proposed a Vision–Language–Action architecture with a five-phase planning head and VQA instruction conditioning for 7-DoF robotic cable routing on Open X-Embodiment (`berkeley_cable_routing`), achieving a **+82.2% improvement in WTA-10** and **0.0148 MAE**.
- Ablated interchangeable vision and language backbones (**MaxViT, ConvNeXt, MobileViT, CLIP, DistilBERT**) and evaluated **ShaGCAM** and **LimeCAM** attention fusions for task-focused visual grounding.

### Mind-Wander: Dual-Stream EEG Framework for Attentional State Inference
**IEEE AI-SIIS 2026 · Accepted · Hyderabad** · [Repository](https://github.com/sparsh0106/EEG-Mind-Wandering)

- Developed a dual-stream EEG architecture fusing raw-waveform features from a 1D-CNN / dilated TCN with spectral band-power features via cross-attention.
- Achieved **96.9% accuracy** and **97.2% F1** across **22,271 windows from 12 subjects** under strict leave-one-subject-out (LOSO) evaluation, outperforming EEGNet, ResNet-CNN, and CNN–TCN baselines.

---

## Selected Projects

### Robotics & Autonomous Systems

- **Canary Gas-Monitoring Rover (Autonomous Mining Robot Capstone)** — Designed a custom rocker-based suspension with a differential-bar mechanism, inverse kinematics, and URDF assets simulated in PyBullet and NVIDIA Isaac Sim/Lab (with PPO terrain-curriculum locomotion). Integrated **ESP32** and **NVIDIA Jetson Nano** with **RPLiDAR, IMU, wheel encoders, and CH₄/CO gas sensors**, implementing an **Extended Kalman Filter (EKF)**, LiDAR SLAM, BFS exploration, and spatial gas-threshold alert mapping.
- **4-DOF Robotic Manipulator & [ROS 2 LiDAR Navigation Stack](https://github.com/sparsh0106/ros2-obstacle-avoidance-bot)** — Developing a 4-DOF serial robotic arm covering kinematic modeling, actuator selection, 3D-printed links, wrist-mounted RGB-D sensing, and MoveIt 2 motion planning; paired with a ROS 2 / Gazebo mobile-robot simulation using custom URDFs, `ros_gz_bridge`, SLAM Toolbox, and a 3-phase `/scan` → `/cmd_vel` LiDAR obstacle-avoidance controller.
- **Self-Balancing Two-Wheel Robot (CAD & Multibody Simulation)** — Modeled platform and wheel components in SolidWorks and assembled the dynamic two-wheel mechanism in MATLAB/Simulink Simscape Multibody with rigid-frame transforms, angular-position sensing, and tilt/displacement force-feedback control.

### LLM Engineering, RAG & Inference

- **[JARVIS: Memory-Augmented Local AI Agent](https://github.com/sparsh0106/JARVIS)** — Co-developed a local `Qwen3-4B` assistant using 4-bit GGUF inference (`llama.cpp`) with real-time token streaming, sandboxed tool execution, and persistent hybrid memory (**FAISS + TF-IDF + RRF + Cross-Encoder**). Query-aware retrieval and KV-cache prefix reuse lowered **P95 TTFT from 186.2 ms to 71.6 ms**.
- **[Smart MCQ Solver: Multi-Stage Retrieval & Reranking](https://github.com/sparsh0106/DLGenAI-Project-23f2000274)** — Built a three-stage RAG pipeline (top-20 FAISS retrieval, top-5 Cross-Encoder reranking, zero-shot NLI scoring) alongside LoRA-tuned BERT and a Streamlit app; achieved **0.734 MAP@3** (vs. `0.385` TF-IDF and `0.547` bi-encoder baselines) across five W&B-tracked encoder ablations.
- **[AISHE LLM Data Analyst](https://github.com/sparsh0106/LLM-Data-Analyst)** — Natural-language analytics Gradio interface over ~52,000 Indian higher-education institutions using `Llama 3.3 70B` (via Groq) to map questions into grounded Pandas operations and Matplotlib charts.
- **LLM/VLM Fine-Tuning, [Speculative Decoding](https://github.com/sparsh0106/Speculative-Decoding) & Agentic SQL–RAG** — 4-bit QLoRA instruction fine-tuning of **Mistral-7B** (ablating LoRA rank, alpha, and target projections); QLoRA VLM adaptation for structured invoice PDF-to-JSON parsing; from-scratch PyTorch speculative decoding (`SmolLM2`); and a LangChain + Ollama regex-validated Text-to-SQL & RAG inventory assistant over SQLite.

### Computer Vision, Edge AI & Embedded Systems

- **[Industrial Edge Defect Detection & INT8 Inference](https://github.com/sparsh0106/industrial-edge-defect-detection)** ([Benchmark Study](https://github.com/sparsh0106/MVTec-Metal-Nut-Defect-Detection)) — Converted MVTec AD (`metal_nut`) pixel masks to YOLO annotations and trained **YOLO26n** (**81.94%–87.0% mAP@0.5** on held-out test splits). Exported FP32 ONNX and applied **static INT8 PTQ** (**71.3% model size reduction**), reaching **42.96–133.68 FPS** on CPU via OpenCV DNN + ONNX Runtime inside a multi-arch Docker container.
- **[Galaxy Watch4 Raw Multi-Wavelength PPG Engine](https://github.com/sparsh0106/watch4-raw-ppg)** — Wear OS Kotlin foreground sensor service and real-time physiological DSP engine streaming Green/Red/IR PPG + 3-axis IMU with adaptive **NLMS** motion cancellation, HR/HRV/SpO₂ extraction, Health Connect publishing, and a live Python telemetry dashboard.
- **YOLOv8n Edge Deployment (Raspberry Pi 3, 1 GB RAM)** — Adapted pretrained YOLOv8n for memory-constrained CPU real-time phone detection with OpenCV, state-aware Pygame audio alerts, and Flask/MJPEG remote video streaming.
- **Additional Applied Systems** — [Modbus RTU Energy Gateway](https://github.com/sparsh0106/modbus-energy-gateway) (RS-485 telemetry for L&T WL4000 meters), [DrowsAlert](https://github.com/sparsh0106/UCS532-Computer-Vision-GAMMA) (OpenCV + dlib 68-point EAR/MAR driver fatigue monitoring), [Chest X-Ray Pneumonia Classification](https://github.com/sparsh0106/X-Ray-Lung-Classifier) (gamma correction + CLAHE + ResNet-50 over 5,216 scans), and [RideScope](https://github.com/sparsh0106/Strava-Web-App-Dashboard) (PostgreSQL + TypeScript cycling analytics dashboard with Android Samsung Health sync).

### Biomedical Signal Processing

- **PhysioFusion & Multi-Scale Biosignal Classification** — Designed a cross-modal attention network with learned gated fusion over 32-channel EEG and peripheral biosignals on DEAP (Valence, Arousal, Dominance, Liking); built an Optuna-tuned CNN-LSTM on [PhysioNet Motor-Imagery EEG](https://github.com/sparsh0106/PhysioNet-EEG-Motor-Movement) (109 subjects) and a multi-scale 1D-CNN/ANN on [MIT-BIH ECG Arrhythmia](https://github.com/sparsh0106/ECG-Arrhythmia-Classification) (112,544 beats, SMOTE & focal loss).

---

## Technical Skills

- **Programming & Tools:** Python, C/C++, SQL, Linux, Git/GitHub, Docker
- **Robotics & Middleware:** ROS 2, Gazebo, NVIDIA Isaac Sim/Lab, PyBullet, MoveIt 2, RViz2, URDF, `ros_gz_bridge`
- **Mechanical Design & Control:** SolidWorks, Creo, MATLAB/Simulink, Simscape Multibody, forward/inverse kinematics, actuator selection
- **Embedded Systems & Sensors:** NVIDIA Jetson Nano, ESP32, Raspberry Pi, Wear OS (Kotlin), RPLiDAR, RGB-D, IMU, CH₄/CO gas sensors, wheel encoders, Modbus RTU / RS-485
- **State Estimation & Navigation:** Extended Kalman Filter (EKF), wheel odometry, LiDAR-based SLAM, BFS exploration, localization, motion control
- **ML, LLMs & Retrieval:** PyTorch, Hugging Face Transformers, PEFT (LoRA/QLoRA), VLA, Reinforcement Learning (PPO), FAISS, Sentence Transformers, Hybrid Retrieval, Cross-Encoder Reranking, scikit-learn, NumPy, Pandas
- **Inference Optimization & Vision:** `llama.cpp`, ONNX Runtime, INT8/4-bit Quantization, KV-Cache Optimization, OpenCV, YOLO, MNE-Python, WFDB, Optuna

---

Open to research and engineering opportunities in **robotics, autonomous systems, embodied AI (VLA), edge vision, and local LLM systems**.
