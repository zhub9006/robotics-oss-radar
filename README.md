# 🤖 Robotics OSS Radar

> **A living research hub for the open-source robotics & autonomous systems podcast.**  
> Tracking the most actively developed projects, surfacing recent breakthroughs, and generating episode ideas — one commit at a time.

---

## 📡 How This Works

This radar scans the most active open-source robotics and autonomous systems repositories on GitHub. Each entry includes:
- **Project overview** — what it is and why it matters
- **Recent development highlights** — pulled directly from the latest commits
- **Potential episode topics** — angles worth exploring on the podcast

---

## 🏎️ Project #1 — [commaai/openpilot](https://github.com/commaai/openpilot)

| Field | Details |
|---|---|
| ⭐ Stars | 61,324 |
| 🗣️ Language | Python |
| 🏷️ Topic | Robotics, ADAS, Consumer Autonomy |
| 🔥 Activity | **Extremely active** — daily commits |

### What It Is
openpilot is an open-source **operating system for robotics**, primarily deployed as an aftermarket advanced driver-assistance system (ADAS) upgrade for 300+ consumer vehicles. Built by comma.ai, it turns a $200 device into a lane-centering, adaptive cruise control system powered by end-to-end neural networks.

### 🔬 Recent Development Highlights *(as of June 2026)*
| Commit | What's Happening |
|---|---|
| `bump opendbc - ID.4 release` | **VW ID.4 support just shipped** — expanding the supported vehicle fleet to another major EV |
| `Add driverMonitoringEscalation for stock DM trigger` | Improving driver monitoring safety logic — escalation triggers for stock DM events |
| `modeld test: 1ms extra buffer` | Fine-tuning the neural network model pipeline timing — precision-level engineering |
| `op.sh: fix arg quoting` | Shell tooling hardening — shows active DevEx investment |

### 🎙️ Potential Episode Topics
- **"The $200 Self-Driving Upgrade"** — How openpilot democratizes ADAS, and what it means for the industry
- **"End-to-End Learning in the Wild"** — comma.ai's bet on imitation learning vs. modular AV stacks
- **"The opendbc Project"** — How open-source CAN bus databases are unlocking vehicle interoperability
- **"Safety at the Edge"** — Driver monitoring escalation logic and the ethics of aftermarket autonomy
- **"Community-Driven Vehicle Support"** — How 300+ car models got supported by a small team + open community

---

## 🚗 Project #2 — [ApolloAuto/apollo](https://github.com/ApolloAuto/apollo)

| Field | Details |
|---|---|
| ⭐ Stars | 26,660 |
| 🗣️ Language | C++ |
| 🏷️ Topic | Autonomous Driving, Full-Stack AV Platform |
| 🔥 Activity | **Active** — major version releases |

### What It Is
Apollo is Baidu's **open autonomous driving platform** — one of the most comprehensive full-stack AV systems available in open source. It covers perception, prediction, planning, control, HD mapping, and simulation, and is used by dozens of automotive OEMs and research institutions worldwide.

### 🔬 Recent Development Highlights *(as of June 2026)*
| Commit | What's Happening |
|---|---|
| `feat: add Apollo 11.0 bev+occ` | **Apollo 11.0 ships BEV + Occupancy perception** — Bird's Eye View and 3D occupancy grid models replacing traditional LiDAR pipelines |
| `recover seyond lidar driver` | Restoring support for **Seyond LiDAR** hardware — expanding sensor ecosystem compatibility |
| `update seyond lidar driver conf` | Sensor driver configuration hardening for production deployments |

### 🎙️ Potential Episode Topics
- **"Apollo 11.0 & the BEV Revolution"** — How Bird's Eye View transformers are replacing point cloud processing in AV perception
- **"Occupancy Networks: The New Map"** — Why 3D occupancy grids may be the future of scene understanding
- **"Open-Source AV at Scale"** — How Baidu open-sourced a production AV stack and what that means for the industry
- **"LiDAR Wars"** — The sensor hardware ecosystem (Velodyne, Ouster, Seyond) and how open-source drivers shape adoption
- **"From Apollo to Robotaxi"** — Tracing how open-source Apollo code ends up in commercial robotaxi fleets

---

## 🌍 Project #3 — [carla-simulator/carla](https://github.com/carla-simulator/carla)

| Field | Details |
|---|---|
| ⭐ Stars | 14,049 |
| 🗣️ Language | C++ / Python |
| 🏷️ Topic | AV Simulation, Unreal Engine, Synthetic Data |
| 🔥 Activity | **Very active** — UE5 migration in full swing |

### What It Is
CARLA is an **open-source simulator for autonomous driving research**, built on Unreal Engine. It provides photorealistic urban environments, a rich sensor suite (cameras, LiDAR, radar, semantic segmentation), traffic simulation, and Python APIs — making it the go-to simulation platform for AV research teams globally.

### 🔬 Recent Development Highlights *(as of June 2026)*
| Commit | What's Happening |
|---|---|
| `feat(sensor): port Hybrid Solid-State LiDAR to ue5-dev` | **Hybrid Solid-State LiDAR sensor now on UE5** — bringing next-gen sensor simulation to the new engine |
| `docs: mention Ubuntu 24.04 support in UE5 build guides` | UE5 build now officially supports Ubuntu 24.04 — lowering the barrier to entry for researchers |
| `docs(map): document left-handed traffic support on ue5-dev` | Left-hand traffic (UK, Japan, etc.) support documented — expanding global research applicability |
| `fix(sensor): repair latent bugs in GPU pixel readback path` | GPU rendering pipeline bug fixes — critical for sensor fidelity in simulation |
| `fix(streaming): make ServerSession::CloseNow idempotent` | Networking stability fixes in the simulation server |

### 🎙️ Potential Episode Topics
- **"CARLA Goes Unreal 5"** — What the UE5 migration means for photorealism, performance, and the future of AV simulation
- **"Sim-to-Real Transfer"** — How teams use CARLA to train models that actually work on real roads
- **"Synthetic Data at Scale"** — The role of simulation in building AV perception datasets without driving a single mile
- **"LiDAR in the Simulator"** — Hybrid solid-state LiDAR simulation and why sensor fidelity matters for training
- **"Global AV Testing"** — Left-hand traffic, international road rules, and how simulation enables global AV development

---

## 📊 Radar Summary Table

| Project | Stars | Language | Activity Level | Core Theme |
|---|---|---|---|---|
| [commaai/openpilot](https://github.com/commaai/openpilot) | 61,324 ⭐ | Python | 🔴 Daily | Consumer ADAS & Robotics OS |
| [ApolloAuto/apollo](https://github.com/ApolloAuto/apollo) | 26,660 ⭐ | C++ | 🟠 Weekly | Full-Stack AV Platform |
| [carla-simulator/carla](https://github.com/carla-simulator/carla) | 14,049 ⭐ | C++ | 🟠 Weekly | AV Simulation & Synthetic Data |

---

## 🗓️ Tracking & Updates

Open issues in this repo are used to track upcoming releases, project milestones, and episode planning.  
See: [Projects to Revisit & Upcoming Releases](../../issues/1)

---

## 🤝 Contributing

Spotted a hot new robotics repo? Open a PR or issue with:
- Repo link
- Why it's worth tracking
- Suggested episode angle

---

*Last updated: June 2026 | Curated for the Robotics OSS Podcast*
