# Devices

Here's everything running in my homelab—local nodes, cloud VMs, networking gear, and how it's all wired and powered.

![Homelab Network & Power Diagram](../assets/homelab.svg)

| Device | OS / Type | Specs | Connected To | Power | Role |
|---|---|---|---|---|---|
| **Local Nodes** | | | | | |
| [Ryzen Node (PVE)](#ryzen-node-pve) | Proxmox VE | Ryzen 3 3200G, 24 GB DDR4, 128 GB + 1 TB SSD | TL-ES208 (Ports 6 & 7) | APC UPS | Main server (LXCs & VMs) |
| [HP T530](https://www.hp.com/us-en/shop/pdp/hp-t530-thin-client-p-7fq52ut-aba-1) (`ZIMA-OS`) | ZimaOS | AMD GX-215JJ, 4 GB DDR4, 240 GB SSD + 1 TB HDD | TL-SG105E (Port 2) | UPS power strip | NAS, small apps & media |
| [Dell Wyse 3040](https://www.dell.com/en-in/shop/wyse-endpoints-and-software/wyse-3040-thin-client/spd/wyse-3040-thin-client) (`WYSE-P`) | Debian Minimal | Atom x5-Z8350, 2 GB DDR3L, 8 GB eMMC | TL-ES208 (Port 5, Port 4 via UE300C) | UPS power strip | Reverse proxy, Pi-hole 1, Cloudflared |
| [Dell Wyse 3040](https://www.dell.com/en-in/shop/wyse-endpoints-and-software/wyse-3040-thin-client/spd/wyse-3040-thin-client) (`WYSE-S`) | Debian Minimal | Atom x5-Z8350, 2 GB DDR3L, 8 GB eMMC | TL-SG105E (Port 1) | Regular strip (no backup) | Pi-hole 2, Cloudflared |
| **Cloud (Oracle Free Tier)** | | | | | |
| [Oracle Cloud](https://www.oracle.com/in/cloud/free/) (`CLOUD-NANO`) | Ubuntu 24.04 | 1/8 OCPU (EPYC 7551), 1 GB RAM, 50 GB | 50 Mbps | Cloud | Glance, Arcane, Pi-hole 3 |
| [Oracle Cloud](https://www.oracle.com/in/cloud/free/) (`oci-amd-1`) | Ubuntu 24.04 | 1/8 OCPU (EPYC 7551), 1 GB RAM, 100 GB | 50 Mbps | Cloud | WireGuard (`wg-easy`) for media stack |
| [Oracle Cloud](https://www.oracle.com/in/cloud/free/) (`oci-amd-2`) | Ubuntu 24.04 | 1/8 OCPU (EPYC 7551), 1 GB RAM, 100 GB | 50 Mbps | Cloud | Cron jobs & temp backups |
| **Networking** | | | | | |
| ISP Router | Fiber Router | — | TL-WR1502X (WAN) | Router UPS | Internet connection |
| TP-Link TL-WR1502X | Travel Router | AX1500 Wi-Fi 6 (1201 + 300 Mbps), 2x 1GbE, USB-C | ISP Router → TL-ES208 (Port 1) | UPS power strip | Main router |
| [TP-Link ES208G](https://amzn.in/d/0aRFohPV) (`TL-ES208`) | Managed Switch | 8x Gigabit ports, fanless metal, Omada | TL-WR1502X (Port 1) → TL-SG105E | UPS power strip | Main switch |
| [TP-Link TL-SG105E](https://amzn.in/d/0dxaZiNP) | Smart Switch | 5x Gigabit ports, VLAN, QoS, IGMP | TL-ES208 (Port 8 → Port 5) | APC UPS | Extra ports for secondary gear |
| [TP-Link Archer C6](https://amzn.in/d/03ZuGXe5) | Wi-Fi AP | AC1200 (867 + 400 Mbps), 5x Gigabit ports | TL-ES208 (Port 2) | UPS power strip | Home Wi-Fi |
| **Power & Peripherals** | | | | | |
| [APC Back-UPS BX600C-IN](https://amzn.in/d/0hx4ceLl) | UPS | 600VA / 360W, 3 outlets | — | Regular strip (no backup) | Backup for PVE & TL-SG105E |
| Router UPS *(x2)* | Mini UPS | Battery backup | — | Regular strip (no backup) | Keeps ISP Router online |
| [Tapo P110](https://amzn.in/d/0hs3AECn) | Smart Plug | 16A, energy monitoring | Wi-Fi | Wall outlet | Power tracking & control |
| [Acer EK240Y P6](https://amzn.in/d/0iCqTYeg) | Monitor | 23.8" 1080p IPS, 100Hz, HDMI/VGA | HDMI Switch | Regular strip (no backup) | Display for local access |
| [HP KM 180](https://amzn.in/d/0gqhDY6f) | Keyboard & Mouse | Wired USB, 1200 DPI | USB | Connected PC | Input for local access |
| [TP-Link Tapo C200](https://www.tp-link.com/in/home-networking/cloud-camera/tapo-c200/) *(x2)* | Wi-Fi Camera | 1080p, pan/tilt, IR, RTSP/ONVIF | Wi-Fi | UPS power strip | Home cameras |

For power, critical gear stays on backup while non-essential stuff sits on a regular strip with no backup. The **APC UPS** keeps **PVE** and **TL-SG105E** running, the **Router UPS** keeps the **ISP Router** up, and the main router, **TL-ES208**, **Archer C6**, **WYSE-P**, **HP T530**, and cameras all plug into the UPS-backed strip. **WYSE-S**, the monitor, and the UPS units themselves plug into the unbacked strip.

---

## Ryzen Node (PVE)

<!-- ![Ryzen Node (PVE)](images/pve.jpg) -->

This was my very first PC, now repurposed as a Proxmox server for LXC containers and virtual machines. When the old motherboard stopped working, I replaced it with an ASRock B450M board, added another 16 GB RAM stick, and put in extra cooling fans:

- **Motherboard:** [ASRock B450M-HDV R4.0](https://amzn.in/d/0hXTsmtx) (AM4, mATX)
- **CPU & Cooler:** [AMD Ryzen 3 3200G](https://amzn.in/d/0i16vl6U) (Vega 8) + Ant Esports ICE-C612 V2 ARGB
- **RAM:** [24 GB Corsair Vengeance LPX DDR4 3200MHz CL16](https://amzn.in/d/07SOLLxF) (`1x16GB` + `1x8GB`)
- **Storage:** 128 GB SSD + [SanDisk 1 TB Portable SSD](https://amzn.in/d/0fG1iE3L) (USB 3.2 Gen 2)
- **NIC:** [H!Fiber Intel 82576 Dual-Port 1G Gigabit NIC](https://amzn.in/d/0fAuUKzX)
- **PSU:** [Cooler Master MWE 450 Bronze V2 230V](https://www.coolermaster.com/en-in/products/mwe-450-bronze-v2-230v.html) (450W, 80+ Bronze)
- **Case & Fans:** [Ant Esports Elite 1000 PS](https://amzn.in/d/0ct8ADTc) + [5x Ant Esports Darkflow 120mm PWM fans](https://amzn.in/d/0ftxFsfO)

---

<details>
<summary>Cables & Power Strips</summary>

- **Power strips:** 2x [GM 3060 extension boards](https://amzn.in/d/01WkJvex) (`10A`, `250V`, 4 sockets, 2m cord)
- **Display switching:** [Sounce 2-port passive HDMI switch](https://amzn.in/d/06qqLRi3) (4K 60Hz): 1x HDMI from switch to the Acer monitor, 1x HDMI from PVE to the switch, and 1x DisplayPort-to-HDMI cable shared across the HP T530 and Wyse nodes
- **Ethernet cables:** 4x [Cat6 patch cables](https://www.amazon.in/dp/B0FXB5CJJQ) (`0.5 m`), 8x [FEDUS Cat5e cables](https://amzn.in/d/06ePLcYr) (`1 m`), 1x [UGREEN Cat 6 braided](https://amzn.in/d/0aNwDgoq) (`2 m`, Proxmox dual LAN), and 1x [UGREEN Cat 7 flat](https://amzn.in/d/0hg8u1K2) (`3 m`, run to the TV)

</details>
