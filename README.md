# Private Jet Wi-Fi Guide

ATA 23 cabin connectivity troubleshooting reference for business jets — isolate modem (`ATG`/`SATCOM`) vs. cabin access point (`CMS`) faults in a single zero-dependency static page.

[![Live Guide](https://img.shields.io/badge/Live_Guide-GitHub_Pages-33707F?style=flat)](https://osaka-research.github.io/private-jet-wifi-guide/)
[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/private-jet-wifi-guide?style=flat)](https://github.com/Osaka-Research/private-jet-wifi-guide/stargazers)
[![Repo Size](https://img.shields.io/github/repo-size/Osaka-Research/private-jet-wifi-guide?style=flat)](https://github.com/Osaka-Research/private-jet-wifi-guide)
[![Last Commit](https://img.shields.io/github/last-commit/Osaka-Research/private-jet-wifi-guide?style=flat)](https://github.com/Osaka-Research/private-jet-wifi-guide/commits/main)

```mermaid
flowchart LR
  subgraph Connectivity["Connectivity Side (Steps 02, 03, 05, 06, 07)"]
    A["Satellite / Ground Tower<br/>Signal Source"] -->|RF link| B["Modem (MCU)<br/>ATG or SATCOM LRU"]
  end
  subgraph Cabin["Cabin Wi-Fi Side (Steps 01, 04)"]
    B -->|LAN handoff| C["Cabin Access Point<br/>CMS Wi-Fi Radio"]
    C -->|802.11 Wi-Fi| D["Passenger Device<br/>Phone / Laptop / Tablet"]
  end
```

[Live Guide](https://osaka-research.github.io/private-jet-wifi-guide/) · [Why This Exists](#why-this-exists) · [Features](#features) · [Quick Start](#quick-start) · [Systems Covered](#systems-covered) · [Fault Reference](#fault-reference) · [Repository Files](#repository-files)

---

## Why This Exists

"No internet" in an aircraft cabin almost never means a single broken component. Ground FBO links mask dead onboard modems until rotation, passengers mistake a hung cabin access point for a satellite outage, and repeated circuit-breaker resets wipe fault codes that avionics maintenance needs.

| Dimension | Ad-Hoc Cabin Guesswork | Private Jet Wi-Fi Guide |
| --- | --- | --- |
| **Fault Isolation** | Pull breakers blindly or blame the climb | Separates `MCU` uplink faults from `CMS` access-point hangs first |
| **System Coverage** | Generic router advice | Specific to Gogo AVANCE, Honeywell JetWave, Viasat Ka-band, and Starlink Aviation |
| **Maintenance Handoff** | Repeated resets mask latching fault codes | Single-cycle breaker rule + `LRU` dataplate & LED logging for ATA 23 squawks |
| **Runtime & Hosting** | Heavy docs portals or PDFs | Single self-contained `index.html` (~25 KB), works offline or on GitHub Pages |

---

## Features

- **Connectivity vs. Cabin Wi-Fi Triage**: Pinpoints whether the failure sits on the RF/modem path (`Satellite/Tower -> MCU`) or the local wireless LAN (`CMS AP -> Device`).
- **7-Step Quick-Fix Checklist**: Ordered diagnostic sequence covering AP power-cycling, `MCU` LED reading, radome/terrain checks, passenger vs. crew `SSID` separation, plan status, single `CMS` breaker cycling, and `LRU` handoff.
- **4 Major Aviation Connectivity Systems**: Side-by-side breakdown of link bands, typical failure modes, and first-move actions across `ATG`, `Ka-band SATCOM`, and `LEO Ku/Ka`.
- **LED & Fault-Code Reference**: Decodes `MCU` solid red, slow amber blink, `ATG` no-service banners, missing SSIDs, and `BUC` fault lights.
- **Avionics Glossary & Aircraft Scope**: Defines `ATG`, `SATCOM`, `MCU`, `CMS`, `LRU`, `BUC`, `STC`, and `AFMS`, and maps applicability across business jets and VIP transports.
- **Zero-Build Static Page**: Self-contained HTML/CSS with inline SVG signal diagram, automatic light/dark mode (`prefers-color-scheme`), and `TechArticle` / `FAQPage` JSON-LD metadata.

---

## Quick Start

Use the hosted guide immediately at **[osaka-research.github.io/private-jet-wifi-guide](https://osaka-research.github.io/private-jet-wifi-guide/)**, or run a local copy in 3 steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Osaka-Research/private-jet-wifi-guide.git
   cd private-jet-wifi-guide
   ```
2. **Serve the static site locally** (or open `index.html` directly in any browser):
   ```bash
   python3 -m http.server 8000
   ```
3. **Verify it is serving:**
   ```bash
   curl -sI http://localhost:8000/index.html | head -n 1
   # HTTP/1.0 200 OK
   ```
   Then open `http://localhost:8000` in your browser.

---

## Systems Covered

| System | Link Type | Typical Failure | First Move |
| --- | --- | --- | --- |
| **Gogo AVANCE L5/LX** | `ATG · EVDO/5G` | Tower handoff drop near CONUS edge | Wait one handoff cycle; confirm inside coverage map |
| **Honeywell JetWave** | `Ka-band SATCOM` | Antenna loses satellite lock in steep bank | Reboot `MCU`; confirm radome clear of ice/de-ice fluid |
| **Viasat Ka-band** | `Ka-band SATCOM` | Beam-edge fade, heavy-rain attenuation | Check beam coverage map; wait out weather cell |
| **Starlink Aviation** | `LEO Ku/Ka` | Terminal firmware stall | Power-cycle terminal; confirm `STC` firmware is current |

**Applicable aircraft:** Gulfstream (`G650`, `G700`, `G550`, `GIV`), Bombardier (`Global 7500`, `Global 6000`, `Challenger 350`, `Challenger 605`), Dassault (`Falcon 8X`, `Falcon 6X`, `Falcon 2000`), Cessna (`Citation Longitude`, `Citation X`, `Citation Sovereign`), Embraer (`Praetor 600`, `Legacy 500`, `Phenom 300`), Boeing/Airbus (`BBJ`, `ACJ319/320`), and militarized VIP/transport airframes (`VC-25A`, `C-32A`, `C-37A/B`, `C-40B/C`, `E-4B`, `C-21A`, `C-130`, `KC-135`).

---

## Fault Reference

| Indication | System | Meaning | Action |
| --- | --- | --- | --- |
| **MCU LED solid red** | JetWave / Viasat | Modem control unit lost sync with SATCOM network | Full modem reboot; if persistent, `LRU` swap at next maintenance stop |
| **MCU LED slow amber blink** | JetWave / Viasat | Acquiring lock (normal for 60–90s after reboot or level-off) | Wait before troubleshooting further |
| **ATG "no service" banner** | Gogo AVANCE | Outside CONUS tower coverage or over open water | Confirm against `ATG` coverage map before opening a squawk |
| **AP won't broadcast SSID** | Any (`CMS`-side) | Cabin access point hung while modem may be healthy | Power-cycle the AP only; leave the modem running |
| **BUC fault light** | JetWave / Viasat | Block up-converter transmit fault on antenna assembly | Ground the system; `BUC` swap is line maintenance |

---

## Repository Files

| File | Purpose |
| --- | --- |
| `index.html` | Complete self-contained ATA 23 troubleshooting guide, inline CSS/SVG diagram, and JSON-LD schema |
| `robots.txt` | Search engine crawl directive pointing to `sitemap.xml` |
| `sitemap.xml` | Canonical sitemap for `https://osaka-research.github.io/private-jet-wifi-guide/` |

---

## Contributing

Corrections to system fault behaviors, `LRU` indications, or airframe applicability are welcome via pull request against `index.html`.

If this reference saved you time on the ramp or in the cabin, consider starring the repository so other flight crew and MRO teams can find it.
