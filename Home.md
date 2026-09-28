# OpenEVSE Integration — Wiki

Welcome to the **OpenEVSE Home Assistant Integration** wiki! This integration provides full local control of your OpenEVSE EV charging station directly within Home Assistant — no cloud required.

---

## 📖 Table of Contents

| Page | Description |
| :--- | :--- |
| [Home](Home) | This page — overview & navigation |
| [Installation](Installation) | Installing via HACS or manually |
| [Configuration](Configuration) | Setting up and configuring the integration |
| [Entities & Platforms](Entities-and-Platforms) | Every entity exposed by the integration |
| [Services Reference](Services-Reference) | Full reference for all `openevse.*` services |
| [Scheduling (Calendar)](Scheduling) | Using the Schedule calendar entity |
| [RFID Management](RFID-Management) | Pairing, managing, and removing RFID tags |
| [Solar PV Divert & Current Shaper](Solar-PV-Divert-and-Current-Shaper) | Smart EV charging with solar and load management |
| [Firmware Updates](Firmware-Updates) | Tracking and installing charger firmware |
| [Troubleshooting](Troubleshooting) | Common problems and solutions |
| [Contributing](Contributing) | How to contribute code or report bugs |
| [Architecture](Architecture) | Internal code structure for developers |

---

## ⚡ Quick Start

1. Install via **HACS** → [Installation](Installation)
2. Restart Home Assistant
3. Go to **Settings → Devices & Services → + Add Integration → OpenEVSE**
4. Enter your charger's hostname or IP (default: `openevse.local`)

---

## ✅ Requirements

| Requirement | Details |
| :--- | :--- |
| Home Assistant | **2024.5** or later |
| OpenEVSE WiFi Firmware | **2.x** minimum; **4.x+** for full features |
| Network | WiFi or Ethernet (LAN-only, no cloud) |
| Installation | Via [HACS](https://hacs.xyz) (recommended) or manual |

---

## 🔗 Key Links

- **GitHub Repository**: https://github.com/firstof9/openevse
- **Issue Tracker**: https://github.com/firstof9/openevse/issues
- **OpenEVSE Card (UI)**: https://github.com/KipK/openevse-card
- **Community Forum**: https://community.home-assistant.io/
- **Discord**: https://discord.gg/Qa5fW2R
