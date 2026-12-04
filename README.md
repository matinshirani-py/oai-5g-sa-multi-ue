# 🚀 OAI 5G SA Multi-UE Testbed
### 📡 Multi-User Equipment Deployment, Validation & Performance Evaluation using RFSimulator

<p align="center">

  **A containerized 5G Standalone experimental environment powered by OpenAirInterface (OAI), Docker Compose, and RFSimulator.**

  <br/>

  ![5G](https://img.shields.io/badge/5G-Standalone-blue?style=for-the-badge)
  ![OAI](https://img.shields.io/badge/OpenAirInterface-OAI-orange?style=for-the-badge)
  ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
  ![RFSimulator](https://img.shields.io/badge/RF-RFSimulator-green?style=for-the-badge)
  ![Status](https://img.shields.io/badge/Status-Validated-success?style=for-the-badge)

</p>

---

## 🌟 Overview

This project implements and validates a **5G Standalone (5G SA) network supporting multiple User Equipments (UEs)** using the OpenAirInterface (OAI) platform and its RFSimulator environment.

The testbed integrates a complete 5G Core Network, an OAI gNB, and three independently running UE instances. Docker Compose is used to orchestrate the network components and simplify deployment and execution.

🎯 **Project Objectives**

- 🧠 Deploy a complete 5G Core Network.
- 📡 Launch an OAI gNB using RFSimulator.
- 📱 Connect three independent UE instances.
- 🔄 Validate synchronization and RRC connectivity.
- 🌐 Verify PDU session establishment and IP allocation.
- 🔗 Evaluate UE-to-UE connectivity.
- 📊 Measure user-plane throughput using iperf3.

---

## 🏗️ System Architecture

The experimental environment consists of three main layers:

- 🧠 **5G Core Network:** Authentication, mobility management, session management, and user-plane connectivity.
- 📡 **Radio Access Network:** OAI gNB connected to the core through N2 and N3 interfaces.
- 📱 **User Equipment:** Three independent OAI NR UE instances communicating through RFSimulator.

### 🧩 Architecture Diagram

```mermaid
flowchart TB
    subgraph CORE["🧠 5G Core Network"]
        MYSQL["MySQL"]
        AMF["AMF"]
        SMF["SMF"]
        UPF["UPF"]
        DN["External Data Network"]
        MYSQL --- AMF
        AMF --- SMF
        SMF --- UPF
        UPF --- DN
    end

    subgraph RAN["📡 Radio Access Network"]
        GNB["OAI gNB"]
        RF["RFSimulator"]
        GNB --- RF
    end

    subgraph UES["📱 User Equipment"]
        UE1["UE1<br/>12.1.1.3"]
        UE2["UE2<br/>12.1.1.2"]
        UE3["UE3<br/>12.1.1.4"]
    end

    AMF <-->|N2 / NGAP| GNB
    UPF <-->|N3 / GTP-U| GNB
    RF <-->|Simulated RF| UE1
    RF <-->|Simulated RF| UE2
    RF <-->|Simulated RF| UE3
```

### 🔧 Network Components

| Component | Function |
|---|---|
| 🗄️ MySQL | Subscriber database |
| 🧠 AMF | Access and Mobility Management |
| 🔄 SMF | Session Management |
| 🌐 UPF | User Plane |
| 🌍 EXT-DN | External Data Network |
| 📡 gNB | 5G New Radio Base Station |
| 📶 RFSimulator | Software-based radio environment |
| 📱 UE1–UE3 | Independent NR User Equipment instances |

---

## 🛠️ Experimental Environment

| Parameter | Configuration |
|---|---|
| 💻 Operating System | Ubuntu 24.04 LTS |
| 🐳 Container Platform | Docker |
| ⚙️ Orchestration | Docker Compose |
| 📡 RAN Platform | OpenAirInterface |
| 📶 Radio Environment | RFSimulator |
| 🧠 Core Network | OAI 5G Core |
| 📶 Deployment Type | 5G Standalone |
| 📱 Number of UEs | 3 |

### 🌐 UE IP Address Allocation

| UE | Container | IP Address |
|---|---|---|
| 📱 UE1 | `rfsim5g-oai-nr-ue` | `12.1.1.3` |
| 📱 UE2 | `rfsim5g-oai-nr-ue2` | `12.1.1.2` |
| 📱 UE3 | `rfsim5g-oai-nr-ue3` | `12.1.1.4` |

---

# ⚙️ Deployment & Execution

## 📋 Prerequisites

- Ubuntu 24.04 LTS
- Docker Engine
- Docker Compose
- OpenAirInterface repository
- Required OAI Docker images
- RFSimulator Compose configuration

## 🚀 1. Navigate to the Project Directory

```bash
cd ~/openairinterface5g/ci-scripts/yaml_files/5g_rfsimulator
```

## 🐳 2. Verify Docker Environment

```bash
docker --version
docker compose version
```

## 🧠 3. Start the 5G Core Network

```bash
docker compose up -d mysql oai-amf oai-smf oai-upf oai-ext-dn
```

## 💚 4. Verify Core Network Health

```bash
docker compose ps
```

## 📡 5. Start the OAI gNB

```bash
docker compose up -d oai-gnb
```

## 📱 6. Launch Three UE Instances

```bash
docker compose up -d oai-nr-ue oai-nr-ue2 oai-nr-ue3
```

## 🔍 7. Verify Deployment Status

```bash
docker compose ps
```

Expected result: all nine containers should be running.

---

# 🧪 Validation & Testing

## 🔄 8. UE Synchronization and RRC Connectivity

```bash
docker compose logs --tail=15 oai-nr-ue
docker compose logs --tail=15 oai-nr-ue2
docker compose logs --tail=15 oai-nr-ue3
```

### 📊 Radio Performance Summary

| UE | RNTI | SINR | RSRP | HARQ Errors |
|---|---:|---:|---:|---:|
| UE1 | f537 | 44.1 dB | -41 dBm | 0 |
| UE2 | 8969 | 45.1 dB | -41 dBm | 0 |
| UE3 | 1626 | 46.3 dB | -41 dBm | 0 |

✅ All three UEs successfully reached `NR_RRC_CONNECTED`.

## 🌐 9. Verify PDU Sessions and IP Allocation

```bash
docker exec -it rfsim5g-oai-nr-ue ip a show oaitun_ue1
docker exec -it rfsim5g-oai-nr-ue2 ip a show oaitun_ue1
docker exec -it rfsim5g-oai-nr-ue3 ip a show oaitun_ue1
```

## 🔗 10. UE-to-UE Connectivity Testing

```bash
docker exec -it rfsim5g-oai-nr-ue ping -c 3 12.1.1.2
docker exec -it rfsim5g-oai-nr-ue3 ping -c 3 12.1.1.3
```

### ✅ Connectivity Test Results

| Source | Destination | Packet Loss |
|---|---|---:|
| UE1 | UE2 | 0% |
| UE1 | UE3 | 0% |
| UE2 | UE1 | 0% |
| UE2 | UE3 | 0% |
| UE3 | UE1 | 0% |
| UE3 | UE2 | 0% |

---

# 📊 Performance Evaluation

## 🚦 11. Throughput Measurement Using iperf3

### 🖥️ Configure UE2 as the Server

```bash
docker exec -it rfsim5g-oai-nr-ue2 iperf3 -s
```

### 📤 UE1 → UE2

```bash
docker exec -it rfsim5g-oai-nr-ue iperf3 -c 12.1.1.2 -t 20 -P 2
```

### 📤 UE3 → UE2

```bash
docker exec -it rfsim5g-oai-nr-ue3 iperf3 -c 12.1.1.2 -t 20 -P 2
```

### 📈 Measured Throughput

| Traffic Direction | Sender | Receiver |
|---|---:|---:|
| UE1 → UE2 | 33.6 Mbit/s | 31.3 Mbit/s |
| UE3 → UE2 | 35.0 Mbit/s | 32.0 Mbit/s |

📌 The reported measurements demonstrate successful user-plane data transfer between independent UE instances.

---

## 🩺 Troubleshooting

| Issue | Recommended Action |
|---|---|
| 🐳 Docker daemon unavailable | Check Docker service |
| ⚠️ Container unhealthy | Inspect container logs |
| 📡 UE synchronization failure | Check gNB and UE logs |
| 🌐 PDU session failure | Verify Core Network services |
| 🔗 Ping failure | Check tunnel interfaces and IP addresses |
| 🚦 iperf3 server busy | Ensure server availability |

---

## 🔁 Quick Restart After Reboot

```bash
cd ~/openairinterface5g/ci-scripts/yaml_files/5g_rfsimulator

docker compose up -d mysql oai-amf oai-smf oai-upf oai-ext-dn

sleep 10

docker compose up -d oai-gnb

sleep 5

docker compose up -d oai-nr-ue oai-nr-ue2 oai-nr-ue3

docker compose ps
```

---

# 🏆 Final Validation Summary

| Validation Item | Result |
|---|---|
| 🧠 5G Core | Healthy |
| 📡 OAI gNB | Running |
| 📶 RFSimulator | Running |
| 📱 Connected UEs | 3 |
| 🔄 RRC Connectivity | CONNECTED |
| 🌐 PDU Sessions | Successful |
| 🔗 UE-to-UE Connectivity | 0% Packet Loss |
| 📊 UE1 → UE2 | 31.3 Mbit/s |
| 📊 UE3 → UE2 | 32.0 Mbit/s |

## 🎯 Conclusion

A functional **three-UE 5G Standalone testbed** was successfully deployed and validated using OpenAirInterface and RFSimulator.

The experimental results confirm successful UE synchronization, RRC connectivity, PDU session establishment, IP allocation, and end-to-end user-plane communication.

The environment establishes a reproducible foundation for further research and experimentation in:

- 📡 5G NR and Radio Access Networks.
- 📊 Multi-UE performance evaluation.
- 🔬 User-plane traffic analysis.
- 🧠 O-RAN and near-RT RIC integration.
- ⚙️ RAN monitoring and xApp development.

---

## 👨‍💻 Author & Project Information

**Author:** Matin Shirani Zadeh

**Project:** OAI 5G SA Multi-UE Testbed

**Technologies:** OpenAirInterface · 5G SA · Docker Compose · RFSimulator

**Version:** 1.0

**Status:** Validated

**Documentation:** Summer 2026

---

<p align="center">

  🚀 **5G SA | OAI | Multi-UE | RFSimulator | O-RAN**

  *Building a foundation for reproducible 5G research and experimentation.*

</p>
