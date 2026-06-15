# Self-Hosted Monitoring Homelab

This project is a self-hosted monitoring stack built on a Dell OptiPlex 7070 Micro running
Proxmox VE.

## Overview

The environment uses an Ubuntu Server VM to run a containerized monitoring stack with Docker Compose.
The platform collects metrics from multiple Linux/Windows systems, visualizes them through Grafana dashboards, 
and generates alerts through Alertmanager when monitored services become unavailable.

## Stack

 - Proxmox VE
 - Ubuntu Server
 - Docker
 - Docker Compose
 - Prometheus
 - Grafana
 - Node Exporter
 - Alertmanager

## Monitored Systems

 - Proxmox Host
 - Ubuntu Monitoring VM
 - Ubuntu target VM
 - Windows Laptop

## Features

 - Linux system monitoring
 - Multi-host metrics collection
 - Grafana dashboards
 - Persistent Grafana storage
 - Prometheus alert rules
 - Alertmanager integration
 - SSH-based administration
 - Cross-platform monitoring 

## Architecture

```text
Dell OptiPlex 7070 Micro
└── Proxmox VE
    ├── Ubuntu Monitoring VM
    │   ├── Prometheus
    │   ├── Grafana
    │   ├── Alertmanager
    │   └── Node Exporter
    │
    └── Ubuntu Target VM
        └── Node Exporter

Windows Laptop
└── Windows Exporter

Prometheus scrapes:
├── Ubuntu Monitoring VM
├── Ubuntu Target VM
├── Proxmox Host
└── Windows Laptop
```

## Skills Demonstrated

 - Linux administration
 - Docker and Docker Compose
 - Virtualization with Proxmox VE
 - Monitoring and observability
 - Prometheus configuration
 - Grafana dashboard management
 - Alertmanager configuration
 - Multi-host monitoring
 - SSH administration
 - Network troubleshooting

## Project Status

Current monitoring targets:
 - Proxmox host
 - Ubuntu Monitoring VM
 - Ubuntu Target VM

All targets are monitored through Prometheus and visualized in Grafana with alerting 
handled by Alertmanager

