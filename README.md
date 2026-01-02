# 📸 FamilyCloud: Self-Hosted Photo Management System

A professional-grade personal cloud migration from Google Photos to a self-hosted Immich instance, running on a repurposed legacy laptop.

## 🌟 Project Overview
This project transforms legacy hardware into a high-performance, private cloud for family photo storage. The goal was to eliminate reliance on subscription-based cloud services while maintaining a "Google Photos-like" user experience for non-technical family members, focusing on privacy, ownership, and data integrity.

### Key Achievements:
* **Infrastructure:** Deployed a full-stack microservices architecture using Docker.
* **Storage:** Successfully managed and expanded Linux Logical Volumes (LVM) for 200GB+ of data.
* **Resilience:** Implemented a 3-2-1 backup strategy with local and cloud redundancy.
* **Troubleshooting:** Navigated complex deployment challenges on the latest Ubuntu 24.04 (Noble Numbat) release.

---

## 🏗 System Architecture & Microservices

The system is built on a modular architecture managed via **Docker Compose V2**. Each component is containerized to ensure isolation and easy scalability.

```mermaid
graph TD
    subgraph Mobile_Devices [Family Phones]
        A[iPhone/Android]
    end

    subgraph Home_Server [Legacy Laptop - Ubuntu 24.04]
        B[Docker Engine]
        subgraph Immich_Stack [Immich Stack]
            C[Immich App Server]
            D[(PostgreSQL DB + pgvecto-rs)]
            E[(Redis Cache)]
            F[Machine Learning - Python/TensorFlow]
        end
    end

    subgraph Backups [Redundancy Strategy]
        G[External HDD - Local Mirror]
        H[Amazon S3 Glacier - Offsite Archive]
    end

    A -- "Auto Upload (WiFi/VPN)" --> C
    C -- "Metadata & Vectors" --> D
    C -- "Assets Storage" --> G
    G -- "Encrypted Sync (Rclone)" --> H
    C -.-> F

```

### Component Breakdown:

* **Immich Core:** Manages the API, user authentication, and photo streaming.
* **PostgreSQL:** Handles persistent metadata storage and vector search for AI.
* **Redis:** Acts as a high-speed message broker for background job queues.
* **Machine Learning:** Dedicated container for facial recognition and object detection.

---

## 🛠 Tech Stack & Tools

* **OS:** Ubuntu Server 24.04 LTS (Noble Numbat)
* **Virtualization:** Docker Engine & Docker Compose V2 (Manual binary installation)
* **Storage:** LVM (Logical Volume Management) + Ext4 File System
* **Networking:** Tailscale VPN (Secure Remote Access)
* **Cloud Infrastructure:** Amazon S3 Glacier Deep Archive (Cold Storage)
* **CLI Tools:** Rsync, Rclone, Nano, SSH

---

## 🧠 Engineering Challenges (Troubleshooting Log)

### 1. Storage Expansion via LVM

**Challenge:** The initial Ubuntu installation allocated only 100GB out of the available 250GB.
**Solution:** Utilized Logical Volume Management (LVM) to expand the capacity "live" without data loss.
**Key Commands:**

* `lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`
* `resize2fs /dev/ubuntu-vg/ubuntu-lv`

### 2. Docker Installation on Ubuntu 24.04 (Noble)

**Challenge:** Official Docker APT repositories encountered `404 Not Found` errors due to early-stage support for the "Noble" release.
**Solution:** Pivoted to the distribution-managed `docker.io` package for the core engine and performed a **manual binary installation of Docker Compose V2** to support modern YAML schema features (like the `name` attribute) required by the Immich stack.

---

## 🛡 Backup Strategy (3-2-1 Rule)

To ensure zero data loss, the system follows a strict redundancy policy:

1. **Live Data (1):** Active Immich instance running on the primary SSD.
2. **Local Backup (2):** Scheduled `rsync` tasks to an external physical HDD.
3. **Offsite Backup (3):** Monthly encrypted sync to **Amazon S3 Glacier Deep Archive** using Rclone, optimized for ultra-low-cost long-term retention.

---

## 🚀 Deployment Status

Current status: **Operational**.

All microservices are healthy and running:

```bash
NAME                IMAGE                               STATUS          PORTS
immich_server       ghcr.io/immich-app/immich-server    running (healthy)   0.0.0.0:2283->2283/tcp
immich_postgres     tensorchord/pgvecto-rs:pg16-v0.2.0  running (healthy)   5432/tcp
immich_machine_learning ghcr.io/immich-app/immich-machine-learning running (healthy) 3003/tcp
immich_redis        redis:6.2-alpine                   running (healthy)   6379/tcp

```

## 🛣 Future Roadmap

* [ ] **Network Hardening:** Implementing Nginx Proxy Manager with Let's Encrypt SSL certificates.
* [ ] **Monitoring:** Setting up Prometheus and Grafana for server health metrics.
* [ ] **Power Management:** Configuring automated wake-on-LAN and UPS integration.

