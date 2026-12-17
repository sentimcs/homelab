# 🏠 Home Lab Infrastructure & Network Documentation

A documented, segmented home lab environment designed for learning enterprise networking, firewall administration, self-hosting, and infrastructure monitoring. Built as a hands-on platform supporting my studies toward a **BSc (Hons) in Computing & IT** and **CompTIA A+ / Network+** certifications.

## 🎯 Objectives

* **Network Segmentation:** Isolate IoT, gaming, work, and lab traffic using **802.1Q VLANs** and stateful firewall rules.
* **Resilience & Observability:** Monitor uptime, service health, and network performance across local containers and physical endpoints.
* **Infrastructure as Practice:** Replicate real-world data center and IT support concepts (reverse proxies, containerization, staging environments, and Layer 2/3 switching).

## 🖥️ Hardware & Network Topology

| Role | Hardware / Model | Details / Notes |
| ----- | ----- | ----- |
| **ISP Modem / Gateway** | **Virgin Media Hub 5** | Primary WAN gateway (Vodafone Wi-Fi Hub used for isolated staging during cutovers). |
| **Firewall / Router** | **Intel NUC5i3RYK** | Running **OPNsense** with a USB 3.0 Gigabit Ethernet adapter for WAN/LAN routing. |
| **Managed Switch** | **Netgear GS308E v4** | 8-port Smart Managed Plus switch handling **802.1Q VLAN tagging** and trunking. |
| **Wireless Access Points** | **2× TP-Link Deco M4R** | Mesh AP mode providing wireless coverage *(evaluating UniFi / Wi-Fi 6E/7 upgrade path)*. |
| **Server Host** | **Ubuntu Linux Server** | Dedicated Docker host running core self-hosted management and monitoring services. |

### Logical Traffic Flow

```text
[ Virgin Media Hub 5 (WAN) ]
            │
            ▼
[ Intel NUC5i3RYK — OPNsense Firewall & Router ]
            │  (802.1Q Trunk)
            ▼
[ Netgear GS308E v4 — Managed Switch ]
   ├── Tagged / Trunk ──► TP-Link Deco M4R (Wi-Fi APs)
   ├── VLAN: Work     ──► Isolated Work Laptop
   ├── VLAN: Gaming   ──► Xbox / Nintendo Consoles
   ├── VLAN: IoT      ──► Smart Home & Unprivileged Devices
   └── VLAN: Lab/Mgmt ──► Ubuntu Docker Server
```

## 🔥 OPNsense Firewall & Routing Configuration

**OPNsense** acts as the central router-on-a-stick, DHCP server, DNS resolver, and stateful firewall across all network segments:

* **Interfaces:**
  * **WAN:** Connected to the Virgin Media Hub 5 (or Vodafone Wi-Fi Hub during isolated staging) via DHCP/Modem mode.
  * **LAN / Trunk:** Single Gigabit uplink carried over the **USB 3.0 Ethernet adapter** to the **Netgear GS308E v4** trunk port, hosting all 802.1Q VLAN sub-interfaces.
* **DNS & DHCP:**
  * **Unbound DNS** provides local hostname resolution and caching per subnet.
  * Dedicated DHCP scopes are assigned to each VLAN to keep addressing cleanly separated.
* **Firewall Rule Philosophy (Default-Deny Inter-VLAN):**
  * **Management / Lab VLAN:** Permitted outbound internet access and administrative access to lower-trust VLANs for troubleshooting.
  * **Work Laptop VLAN:** Outbound internet access only; blocked from reaching all RFC1918 private subnets (Management, IoT, Gaming) to enforce zero-trust isolation.
  * **IoT VLAN:** Outbound internet access only; explicitly blocked from initiating traffic to the Management GUI or trusted devices.
  * **Gaming VLAN:** Isolated from internal subnets with targeted outbound NAT / UPnP handling scoped strictly to console IPs (`Xbox` / `Nintendo`).

## 🛡️ Network Segmentation (VLANs)

| VLAN Name | Purpose | Inter-VLAN Access Policy |
| ----- | ----- | ----- |
| **Management / Home Lab** | OPNsense Web GUI, Netgear switch admin, Ubuntu Docker host | Full admin access; restricted inbound from other VLANs |
| **Work Laptop** | Corporate laptop isolation | Internet only (all internal subnets blocked) |
| **Gaming** | Xbox / Nintendo consoles | Internet only (isolated from LAN/Lab) |
| **IoT** | Smart home & unprivileged devices | Internet only (cannot initiate connections to Management/LAN) |

## 🐳 Self-Hosted Docker Stack

All core services are deployed via Docker Compose on **Ubuntu Linux**:

* [**Homarr**](https://github.com/ajnart/homarr)**:** Centralized, customizable dashboard for quick access to lab services and bookmarks.
* [**Uptime Kuma**](https://github.com/louislam/uptime-kuma)**:** Self-hosted monitoring tool tracking service availability, HTTP endpoints, and latency.
* [**Nginx Proxy Manager**](https://nginxproxymanager.com/)**:** Reverse proxy handling internal domain routing and SSL/TLS termination.
* [**Watchtower**](https://containrrr.dev/watchtower/)**:** Automated container image updates to keep services patched with minimal manual overhead.

### Sanitized `docker-compose.yml`

Below is a sanitized template reflecting the core stack. Replace placeholder environment variables and volume paths with your own before deploying.

```yaml
services:
  homarr:
    container_name: homarr
    image: ghcr.io/ajnart/homarr:latest
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./homarr/configs:/app/data/configs
      - ./homarr/icons:/app/public/icons
      - ./homarr/data:/data
    ports:
      - "7575:7575"
    environment:
      - TZ=Europe/London
    networks:
      - homelab_net

  uptime-kuma:
    container_name: uptime-kuma
    image: louislam/uptime-kuma:1
    restart: unless-stopped
    volumes:
      - ./uptime-kuma/data:/app/data
    ports:
      - "3001:3001"
    environment:
      - TZ=Europe/London
    networks:
      - homelab_net

  nginx-proxy-manager:
    container_name: nginx-proxy-manager
    image: jc21/nginx-proxy-manager:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "81:81"
      - "443:443"
    volumes:
      - ./npm/data:/data
      - ./npm/letsencrypt:/etc/letsencrypt
    environment:
      - TZ=Europe/London
    networks:
      - homelab_net

  watchtower:
    container_name: watchtower
    image: containrrr/watchtower:latest
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - TZ=Europe/London
      - WATCHTOWER_CLEANUP=true
      - WATCHTOWER_SCHEDULE=0 0 4 * * *
    networks:
      - homelab_net

networks:
  homelab_net:
    driver: bridge
```

## 🧪 Staging & Troubleshooting Workflow

To avoid disrupting household connectivity during major firewall or VLAN changes:

1. **Isolated Staging:** Major topology changes are first tested using a secondary **Vodafone Wi-Fi Hub** before cutting over to the primary **Virgin Media Hub 5**.
2. **Switch Validation:** Port PVIDs and 802.1Q tagged/untagged memberships on the **Netgear GS308E v4** are verified per VLAN prior to applying strict OPNsense block rules.

## 🗺️ Roadmap & Upcoming Projects

* [ ] **Wi-Fi Upgrade:** Transition from TP-Link Deco M4R units to **UniFi / Wi-Fi 6E or Wi-Fi 7** access points with native multi-SSID VLAN tagging to eliminate wireless throughput bottlenecks.
* [ ] **Utility Monitoring:** Integrate home utility meter readings into the Ubuntu/Docker monitoring stack for historical usage tracking.
* [ ] **Personal Finance Tracker:** Deploy a self-hosted personal finance tracker using Open Banking APIs.
* [ ] **Infrastructure Documentation:** Expand repository with sanitized network diagrams and backup scripts.

## ⚠️ Security Notice

All sensitive configurations—including public IP addresses, private credentials, API keys, SSL certificates, and exact internal IP mappings—are intentionally omitted from this public repository.

## 👤 Author

Built and maintained as part of my ongoing journey in IT infrastructure, networking, and systems administration.