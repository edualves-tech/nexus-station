# 🚀 Nexus Station — High-Performance 60 FPS MetaTrader 5 Workstation on ARM64

[![Docker](https://img.shields.io/badge/Docker-Container-blue?logo=docker&logoColor=white)](https://www.docker.com/)
[![Architecture](https://img.shields.io/badge/Architecture-ARM64%20(Ampere%2FAWS%2FOCI)-orange?logo=arm&logoColor=white)](https://arm.com/)
[![Display](https://img.shields.io/badge/Display-60%20FPS%20WebP-brightgreen?logo=googlechrome&logoColor=white)](https://kasmweb.com/)
[![Layer](https://img.shields.io/badge/Layer-Hangover%2011.4%20%2B%20Wine-purple?logo=wine&logoColor=white)](https://github.com/AndreRH/hangover)
[![OS](https://img.shields.io/badge/OS-Ubuntu%2024.04%20LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Nexus Station** is an enterprise-grade, containerized trading workstation engineered to run native Windows x86_64 **MetaTrader 5** on 64-bit ARM Linux servers (Oracle Cloud Ampere A1, AWS Graviton, Raspberry Pi 5) with a high-definition, hardware-accelerated **60 FPS WebP video stream** accessible via any modern web browser.

---

## ⚡ Key Engineering Highlights

- **Native ARM64 Execution:** Powered by Ubuntu 24.04 LTS, Hangover 11.4, and FEX-Emu, eliminating the need for bulky full-system virtual machines.
- **Ultra-Fluid 60 FPS GUI:** Direct browser access via KasmVNC 1.3.3 utilizing modern WebP compression for sub-frame input latency and razor-sharp candlestick rendering.
- **Hardened Resource Isolation:** Enforces strict Linux CGroups boundaries (`mem_limit: 8GB`, `cpus: 3.5`) with a dedicated `2GB` `/dev/shm` shared memory buffer acting as virtual VRAM to eliminate GUI artifacts.
- **Institutional Low Latency:** Benchmarked with sub-10ms order execution latency on financial exchanges (B3 / PUMA) when hosted on São Paulo cloud infrastructure.
- **Resource Efficiency:** Idles at ~1.18% CPU and ~750 MB RAM; sustains heavy multi-chart quantitative execution at ~11–18% total system load.
- **Zero Disk Degradation:** In-memory `/dev/shm` runtime buffer eliminates unnecessary NVMe SSD write cycles.

---

## 🚀 Quick Start (Run in 1 Command)

You can launch the entire workstation using Docker Compose without needing to build any source code:

```bash
# 1. Download the production compose file
curl -O https://raw.githubusercontent.com/edualves-tech/nexus-station/main/docker-compose.yml

# 2. Launch the station in background
docker compose up -d
``` 

Accessing the Workstation
Open your web browser and navigate to:  
👉 https://localhost:6901 (or https://YOUR_SERVER_IP:6901)

- Username: ubuntu
- Default Password: changeme (Configurable via VNC_PW environment variable)

---


 ## 🛠️ Configuration & Customization

You can customize the environment variables directly inside docker-compose.yml:

| Variable | Default | Description |
| :--- | :--- | :--- |
| VNC_PW | changeme | Secure password for KasmVNC web login |
| SCREEN_RESOLUTION | 1920x1080 | Virtual display resolution (e.g. 2560x1440, 1920x1080, 1280x720) |
| shm_size | 2gb | Shared memory virtual VRAM buffer for smooth 60 FPS rendering |

Mounting Custom EAs and Indicators
Any Expert Advisors (.ex5) or Indicators placed into your local ./data/MQL5/ folder are automatically mounted directly into the live MetaTrader 5 instance.

---

👨‍💻 Author & Maintainer

Designed and maintained by Eduardo Alves (@edualves-tech).  
Engineered for algorithmic traders, quantitative funds, and cloud architects demanding institutional reliability.

