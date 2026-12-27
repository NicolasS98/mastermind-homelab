# MasterMind Homelab

A self-hosted Linux server built from a repurposed gaming computer to develop practical experience in computer engineering, networking, system administration, and cloud infrastructure.

## Project Overview

I developed this homelab to explore how hardware, operating systems, networking, and software interact outside of a traditional classroom environment.

The server currently hosts a containerized multiplayer Minecraft environment, automated backups, and a custom hardware monitoring application.

## Hardware Specifications

| Component | Specification |
|---|---|
| CPU | Intel Core i7-9700F |
| GPU | NVIDIA RTX 2070 SUPER |
| Memory | 16 GB DDR4 |
| Primary Storage | 512 GB NVMe SSD |
| Secondary Storage | 1 TB HDD |
| Network | Gigabit Ethernet |
| Operating System | Linux Mint Cinnamon |

## Technologies

- Linux
- Docker and Docker Compose
- SSH and SCP
- Bash
- C++
- Python
- Git
- Matplotlib
- TCP/IP Networking

## System Architecture

```mermaid
graph TD
    A[Home Router] --> B[Linux Server]
    B --> C[Docker Engine]
    C --> D[Minecraft Server]
    C --> E[Automated Backups]
    B --> F[System Monitor]
    F --> G[Python Data Analysis]
    E --> H[Secondary Storage]
```

## Implemented Features

### Linux Server Administration

- Headless server operation
- SSH key-based authentication
- Remote development through VS Code
- Firewall configuration
- Persistent filesystem mounting
- User permissions and ownership management

### Containerized Minecraft Server

- Fabric mod loader
- 22 server mods and dependencies
- Docker Compose deployment
- Persistent world storage
- Player allowlisting
- Remote console administration
- Automatic container restart configuration
- Multiplayer connectivity testing

### Automated Backups

- Scheduled backups every six hours
- Seven-day retention policy
- Compressed archives
- Dedicated secondary storage
- RCON-based world saving
- Automated backup cleanup configuration

### Custom System Monitoring

Developed a multithreaded C++ monitoring application that collects:

- CPU utilization and temperature
- GPU utilization and temperature
- RAM and VRAM consumption
- Storage utilization
- Network throughput
- System uptime
- GPU power consumption

Additional functionality includes CSV data logging,
Python statistical analysis, and performance visualization.

## Performance Testing

Conducted controlled CPU workload experiments using stress-ng
to validate system monitoring behavior.

| CPU Workers | Expected Usage | Observed Usage | Temperature |
|---|---:|---:|---:|
| Idle | ~0% | 0.38% | 29°C |
| 2 | 25% | 26.03% | 51°C |
| 4 | 50% | 50.31% | 64°C |
| 6 | 75% | 75.09% | 73°C |

Measured CPU utilization closely followed predicted workload levels across all three tests.

## Technical Challenges

- Resolved NVMe detection issues caused by Intel RST configuration.
- Configured NVIDIA drivers with Secure Boot enabled.
- Established SSH authentication using Ed25519 keys.
- Troubleshot Docker container initialization and mod compatibility.
- Corrected terminal rendering issues in the monitoring application.
- Configured persistent storage across system restarts.

## Future Development

- [ ] Web-based infrastructure dashboard
- [ ] Automated resource alerts
- [ ] Database-backed performance monitoring
- [ ] Local AI model hosting
- [ ] Personal cloud storage
- [ ] Network segmentation
- [ ] Automated infrastructure deployment
- [ ] Cloud integration
- [ ] Backup restoration testing
- [ ] Embedded hardware integration

## Project Status

Active development.

This repository documents my ongoing development of a
personal engineering laboratory and the technical skills
acquired throughout the process.
