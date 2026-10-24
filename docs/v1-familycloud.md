> **Archived: v1, January 2026.** This was the first version of the server: Immich and Plex in
> Docker Compose on a repurposed laptop with 2 GB of RAM. It has since been rebuilt as a Proxmox
> host; see the [main README](../README.md). Kept unchanged below as the starting point.

# 📸 FamilyCloud: Self-Hosted Photo Management System

A professional-grade personal cloud migration from Google Photos to a self-hosted Immich instance, running on a repurposed legacy laptop.

## 🌟 Project Overview

This project transforms legacy hardware into a high-performance, private cloud for family photo storage. The goal was to eliminate reliance on subscription-based cloud services while maintaining a "Google Photos-like" user experience, focusing on privacy, ownership, and data integrity.

**Hardware Specification:**

* **CPU:** Intel Core i3-330M (Legacy non-AVX architecture).
* **RAM:** 2GB DDR3 (Current - Upgrading to 10GB).
* **Storage:** Internal SSD (OS/Database) + WD Elements External HDDs (Mass Storage).

### Key Achievements:

* **Infrastructure:** Deployed a full-stack microservices architecture using Docker Compose.
* **Storage:** Successfully managed and expanded Linux Logical Volumes (LVM) for 200GB+ of data.
* **Networking:** Secured remote access via a Mesh VPN, bypassing CGNAT and complex firewall rules.
* **Resource Optimization:** Tuned a modern microservice stack to run reliably on extreme memory constraints (2GB RAM).

---

## 🏗 System Architecture & Microservices

The system is built on a modular architecture managed via **Docker Compose V2**.

```mermaid
graph TD
    subgraph Mobile_Devices [Family Devices]
        A[Phones/Tablets/TV]
    end

    subgraph Home_Server [Legacy Laptop - Ubuntu 24.04]
        B[Docker Engine]
        
        subgraph Immich_Stack [Photo Management]
            C[Immich Server]
            D[(PostgreSQL)]
            F[Machine Learning]
        end

        subgraph Media_Stack [Home Entertainment]
            P[Plex Media Server]
        end

        I[Tailscale VPN Node]
    end

    subgraph Storage_Backups [Storage & Redundancy]
        G[External HDD - Assets & Movies]
        H[Amazon S3 Glacier]
    end

    A -- "Secure Access" --> I
    I --> C
    I --> P
    C -- "Photos" --> G
    P -- "Movies/TV" --> G
    G -- "Offsite Sync" --> H
    C -.-> F

```

---

## 🛠 Tech Stack & Tools

* **OS:** Ubuntu Server 24.04 LTS (Noble Numbat)
* **Virtualization:** Docker Engine & Docker Compose V2
* **Networking:** **Tailscale VPN** (Zero-Trust Remote Access)
* **Media Streaming:** Plex Media Server (Containerized)
* **Storage:** LVM + Ext4 File System
* **Cloud Infrastructure:** Amazon S3 Glacier Deep Archive
* **Monitoring:** Htop (Real-time resource tracking)

---

## 🧠 Engineering Challenges & Troubleshooting

### 1. Resource Constraints & Stability

**Challenge:** Initial data ingestion caused system freezes and Kernel Panics due to 2GB RAM limitations.
**Solution:** Implemented **Docker Resource Limits** (`deploy.resources.limits.memory`) to cap container usage.

* `immich-server`: 600MB
* `immich-machine-learning`: 500MB
* `postgres/redis`: 350MB combined.
* **Non-AVX CPU:** Configured specialized ML models to maintain functionality on legacy silicon lacking AVX instruction sets.

### 2. Secure Remote Access

**Challenge:** Accessing the server from outside the home network without risky Port Forwarding.
**Solution:** Deployed **Tailscale**. This creates a secure Peer-to-Peer "Overlay Network," allowing devices to communicate as if they were on the same local subnet using WireGuard encryption.

### 3. Docker Installation on Ubuntu 24.04

**Challenge:** APT repository conflicts during the "Noble" early release.
**Solution:** Utilized `docker.io` with a manual binary install of Docker Compose V2 to support the latest YAML schemas.

---

## 🛡 Backup Strategy (3-2-1 Rule)

1. **Live Data (1):** Primary SSD instance.
2. **Local Backup (2):** Scheduled `rsync` to an external HDD.
3. **Offsite Backup (3):** Encrypted sync to **Amazon S3 Glacier** via Rclone.

---

## 🚀 Deployment Status

Current status: **Operational / Ingesting Data**.

```bash
# Resource Monitoring Status (Stable under load)
Mem:  [|||||||||||||||||||| 1.1G/1.79G]
Swp:  [||                  104M/2.00G]

```

## 🛣 Future Roadmap

### Phase 1: Stability & Media (Current)

* [x] **Secure Remote Access:** Tailscale VPN Integration.
* [ ] **Hardware Upgrade:** Boosting RAM to 10GB for full AI/ML feature set.
* [ ] **Media Center:** Deploying Plex Media Server via Docker.

### Phase 2: Advanced Networking & Security

* [ ] **Network Hardening:** Implementing **Nginx Proxy Manager** with Let's Encrypt SSL certificates for secure local HTTPS.
* [ ] **Authentication:** Exploring Authelia or Pomerium for an extra layer of security.

### Phase 3: Monitoring & Observability

* [ ] **Health Metrics:** Setting up **Prometheus** and **Grafana** to visualize CPU/RAM usage and temperature trends.
* [ ] **Log Management:** Centralizing container logs for easier troubleshooting.

### Phase 4: Power & Reliability

* [ ] **Power Management:** Configuring automated **Wake-on-LAN** and UPS integration via NUT (Network UPS Tools).
* [ ] **Automated Backups:** Finalizing Rclone schedules to AWS S3 Glacier.
