# 🚀 OAI 5G SA Multi-UE Testbed

### 📡 Deployment, Validation & Performance Evaluation of a Three-UE 5G Standalone Network Using OpenAirInterface and RFSimulator

\<p&#x20;

align="center">

**A containerized and reproducible 5G Standalone experimental environment powered by OpenAirInterface (OAI), Docker Compose, and RFSimulator.**

\</p>

\<p align="center">





\


\</p>

---

## 📖 Overview

This project provides a **multi-UE 5G Standalone (5G SA) testbed** based on the OpenAirInterface (OAI) platform and its software-based RFSimulator environment.

The experimental setup integrates a complete 5G Core Network, an OAI gNB, and three independently running NR User Equipment instances. Docker Compose orchestrates the network components and provides a convenient deployment workflow.

The testbed was successfully deployed and evaluated to verify UE synchronization, RRC connectivity, PDU session establishment, IP allocation, inter-UE communication, and user-plane throughput.

### 🎯 Project Objectives

- 🧠 Deploy a complete OAI 5G Core Network.
- 📡 Configure and launch an OAI gNB using RFSimulator.
- 📱 Connect three independent NR UE instances.
- 🔄 Validate UE synchronization and RRC connectivity.
- 🌐 Verify PDU session establishment and IP allocation.
- 🔗 Evaluate UE-to-UE connectivity.
- 📊 Measure user-plane throughput using `iperf3`.
- 🔬 Establish a foundation for further 5G and O-RAN experimentation.

---

## 🏗️ System Architecture

The testbed consists of three logical layers:

| Layer                   | Components                   | Main Responsibilities                                                    |
| ----------------------- | ---------------------------- | ------------------------------------------------------------------------ |
| 🧠 5G Core Network      | MySQL, AMF, SMF, UPF, EXT-DN | Authentication, mobility, session management and user-plane connectivity |
| 📡 Radio Access Network | OAI gNB, RFSimulator         | NR access and simulated radio communication                              |
| 📱 User Equipment       | UE1, UE2, UE3                | Network registration, PDU sessions and user-plane traffic                |

### 🧩 Network Architecture Diagram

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

| Component      | Description                             |
| -------------- | --------------------------------------- |
| 🗄️ MySQL      | Subscriber database                     |
| 🧠 AMF         | Access and Mobility Management Function |
| 🔄 SMF         | Session Management Function             |
| 🌐 UPF         | User Plane Function                     |
| 🌍 EXT-DN      | External Data Network                   |
| 📡 OAI gNB     | 5G New Radio Base Station               |
| 📶 RFSimulator | Software-based radio channel simulation |
| 📱 UE1–UE3     | Independent NR User Equipment instances |

---

## 🛠️ Experimental Environment

The original testbed was deployed and validated using the following environment.

| Parameter          | Configuration    |
| ------------------ | ---------------- |
| Operating System   | Ubuntu 24.04 LTS |
| Container Platform | Docker Engine    |
| Orchestration      | Docker Compose   |
| RAN Platform       | OpenAirInterface |
| Core Network       | OAI 5G Core      |
| Radio Environment  | RFSimulator      |
| Deployment Mode    | 5G Standalone    |
| Number of UEs      | 3                |

### 🌐 UE IP Address Allocation

| UE     | Container            | IP Address |
| ------ | -------------------- | ---------- |
| 📱 UE1 | `rfsim5g-oai-nr-ue`  | `12.1.1.3` |
| 📱 UE2 | `rfsim5g-oai-nr-ue2` | `12.1.1.2` |
| 📱 UE3 | `rfsim5g-oai-nr-ue3` | `12.1.1.4` |

---

# ⚙️ Deployment & Execution Guide

This section describes the deployment workflow for the three-UE test scenario.

## 📋 1. Prerequisites

Before starting the deployment, ensure that the following requirements are available:

- Ubuntu 24.04 LTS (recommended).
- Docker Engine.
- Docker Compose V2.
- Access to the required OAI Docker images.
- A compatible OAI RFSimulator configuration.
- Valid UE configuration files.

Verify the Docker installation:

```bash
docker --version
docker compose version
```

## 📥 2. Clone the Repository

Clone the project repository from the university GitLab server:

```bash
git clone <GITLAB_PROJECT_URL>
```

Navigate to the cloned project directory:

```bash
cd oai-5g-sa-multi-ue
```

> **Important:** The UE authentication configuration files are intentionally excluded from version control because they may contain sensitive subscriber credentials. Before deployment, the required local UE configuration files must be prepared at the paths referenced by `docker-compose.yaml`. Do not upload real authentication keys to the repository.

## 📂 3. Verify Project Files

The project directory contains the deployment configuration, supporting files, and execution documentation.

```text
oai-5g-sa-multi-ue/
│
├── README.md
├── docker-compose.yaml
├── mini_nonrf_config.yaml
├── oai_db.sql
├── mysql-healthcheck.sh
├── .gitignore
│
├── conf_files/
│   ├── gnb.sa.band78.106prb.rfsim.yaml
│   ├── nrue.uicc.yaml
│   └── nrue.uicc.conf
│
└── docs/
    └── Multi_UE.pdf
```

The two UE configuration files shown above are local runtime files and are not distributed in the repository.

## 🧠 4. Start the 5G Core Network

Start the required Core Network services:

```bash
docker compose up -d mysql oai-amf oai-smf oai-upf oai-ext-dn
```

Check the container status:

```bash
docker compose ps
```

Inspect the Core Network logs if necessary:

```bash
docker compose logs --tail=50 oai-amf
docker compose logs --tail=50 oai-smf
docker compose logs --tail=50 oai-upf
```

## 📡 5. Start the OAI gNB

After the Core Network services have started, launch the gNB:

```bash
docker compose up -d oai-gnb
```

Inspect the gNB logs:

```bash
docker compose logs --tail=50 oai-gnb
```

## 📱 6. Launch Three UE Instances

Start the three configured UE services:

```bash
docker compose up -d oai-nr-ue oai-nr-ue2 oai-nr-ue3
```

Verify the deployment:

```bash
docker compose ps
```

**Expected deployment:** Nine containers corresponding to the five Core Network services, one gNB, and three UE instances.

---

# 🧪 Validation & Testing

The following procedures were used to validate the experimental environment.

## 🔄 7. UE Synchronization and RRC Connectivity

Inspect the logs of each UE:

```bash
docker compose logs --tail=15 oai-nr-ue
docker compose logs --tail=15 oai-nr-ue2
docker compose logs --tail=15 oai-nr-ue3
```

The successful experimental run showed that all three UEs reached:

```text
NR_RRC_CONNECTED
```

### 📊 Radio Performance Summary

| UE  | RNTI   | SINR    | RSRP    | HARQ Errors |
| --- | ------ | ------- | ------- | ----------- |
| UE1 | `f537` | 44.1 dB | -41 dBm | 0           |
| UE2 | `8969` | 45.1 dB | -41 dBm | 0           |
| UE3 | `1626` | 46.3 dB | -41 dBm | 0           |

✅ All three UEs successfully reached the RRC CONNECTED state during the recorded experiment.

## 🌐 8. Verify PDU Sessions and IP Allocation

Inspect the UE tunnel interfaces:

```bash
docker exec -it rfsim5g-oai-nr-ue ip a show oaitun_ue1

docker exec -it rfsim5g-oai-nr-ue2 ip a show oaitun_ue1

docker exec -it rfsim5g-oai-nr-ue3 ip a show oaitun_ue1
```

Verify that the expected UE IP addresses have been assigned.

## 🔗 9. UE-to-UE Connectivity Testing

Test connectivity between independent UE instances.

**UE1 → UE2**

```bash
docker exec -it rfsim5g-oai-nr-ue ping -c 3 12.1.1.2
```

**UE3 → UE1**

```bash
docker exec -it rfsim5g-oai-nr-ue3 ping -c 3 12.1.1.3
```

### ✅ Recorded Connectivity Results

| Source | Destination | Packet Loss |
| ------ | ----------- | ----------- |
| UE1    | UE2         | 0%          |
| UE1    | UE3         | 0%          |
| UE2    | UE1         | 0%          |
| UE2    | UE3         | 0%          |
| UE3    | UE1         | 0%          |
| UE3    | UE2         | 0%          |

The recorded tests demonstrated successful bidirectional IP connectivity between the three UE instances.

---

# 📊 Performance Evaluation

## 🚦 10. Throughput Measurement Using iperf3

The user-plane performance was evaluated using `iperf3`.

### 🖥️ Configure UE2 as the iperf3 Server

Run the following command:

```bash
docker exec -it rfsim5g-oai-nr-ue2 iperf3 -s
```

### 📤 UE1 → UE2

In another terminal:

```bash
docker exec -it rfsim5g-oai-nr-ue iperf3 -c 12.1.1.2 -t 20 -P 2
```

### 📤 UE3 → UE2

```bash
docker exec -it rfsim5g-oai-nr-ue3 iperf3 -c 12.1.1.2 -t 20 -P 2
```

### 📈 Recorded Throughput Results

| Traffic Direction | Sender Throughput | Receiver Throughput |
| ----------------- | ----------------: | ------------------: |
| UE1 → UE2         |       33.6 Mbit/s |         31.3 Mbit/s |
| UE3 → UE2         |       35.0 Mbit/s |         32.0 Mbit/s |

📌 These measurements demonstrate successful user-plane data transfer between independent UE instances under the recorded experimental conditions.

---

## 🩺 Troubleshooting

| Issue                         | Recommended Action                                   |
| ----------------------------- | ---------------------------------------------------- |
| 🐳 Docker daemon unavailable  | Check Docker service status                          |
| ⚠️ Container unhealthy        | Inspect the relevant container logs                  |
| 📡 UE synchronization failure | Check gNB and UE configurations and logs             |
| 🌐 PDU session failure        | Verify AMF, SMF, UPF and subscriber configuration    |
| 🔗 Ping failure               | Check UE tunnel interfaces, IP addresses and routing |
| 🚦 iperf3 connection failure  | Verify server availability and UE connectivity       |
| 📂 Missing configuration file | Verify the local file paths referenced by Compose    |

Useful diagnostic commands:

```bash
docker compose ps
docker compose logs --tail=100
docker compose config
```

---

## 🔁 Quick Restart After Reboot

Once the Docker environment and local configuration files are prepared, the following commands can be used to restart the testbed:

```bash
cd ~/oai-5g-sa-multi-ue

docker compose up -d mysql oai-amf oai-smf oai-upf oai-ext-dn

sleep 10

docker compose up -d oai-gnb

sleep 5

docker compose up -d oai-nr-ue oai-nr-ue2 oai-nr-ue3

docker compose ps
```

> The delays are intended to give the preceding services time to initialize. Depending on the host system, additional startup time may be required.

---

# 🏆 Final Validation Summary

The three-UE experimental scenario was successfully deployed and validated.

| Validation Item          | Recorded Result |
| ------------------------ | --------------- |
| 🧠 5G Core Network       | Healthy         |
| 📡 OAI gNB               | Running         |
| 📶 RFSimulator           | Operational     |
| 📱 Connected UEs         | 3               |
| 🔄 RRC Connectivity      | CONNECTED       |
| 🌐 PDU Sessions          | Successful      |
| 🔗 UE-to-UE Connectivity | 0% packet loss  |
| 📊 UE1 → UE2 Throughput  | 31.3 Mbit/s     |
| 📊 UE3 → UE2 Throughput  | 32.0 Mbit/s     |

## 🎯 Conclusion

A functional **three-UE 5G Standalone testbed** was successfully deployed and evaluated using OpenAirInterface, Docker Compose, and RFSimulator.

The experimental results confirmed successful UE synchronization, RRC connectivity, PDU session establishment, IP address allocation, and end-to-end user-plane communication.

This testbed provides a reproducible starting point for further research and experimentation in:

- 📡 5G NR and Radio Access Networks.
- 📊 Multi-UE performance evaluation.
- 🔬 User-plane traffic analysis.
- 🧠 O-RAN and near-RT RIC integration.
- ⚙️ RAN monitoring and xApp development.

---

## 📚 Documentation

The detailed execution guide, configuration notes, and experimental procedures are available in the `docs/` directory.

📄 [**Multi-UE Execution Guide**](docs/Multi_UE.pdf)

---

## 👨‍💻 Author & Project Information

| Field               | Information                                          |
| ------------------- | ---------------------------------------------------- |
| Author              | **Matin Shirani Zadeh**                              |
| Project             | OAI 5G SA Multi-UE Testbed                           |
| Technologies        | OpenAirInterface, 5G SA, Docker Compose, RFSimulator |
| Version             | 1.0                                                  |
| Experimental Status | Validated                                            |
| Documentation       | Summer 2026                                          |

---

\<p align="center">

🚀 **5G SA · OAI · Multi-UE · RFSimulator · O-RAN**

*Building a foundation for reproducible 5G research and experimentation.*

\</p>
