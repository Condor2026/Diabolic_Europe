
# 🔪 DIABOLIC EUROPE v3.0

![Condor](DEU.jpg)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=500&color=FF0000&center=true&vCenter=true&width=800&lines=DIABOLIC+EUROPE;OSINT+%7C+Python+%7C+Flask+%7C+Linux;Crime+%7C+Street+Conflicts+%7C+Cybercrime;70%2B+sources+%7C+40%2B+countries;Ransomware+%7C+Data+Breaches+%7C+Riots;Alarm+%7C+Official+Alerts+%7C+Indicators;%22United+in+diversity%22;PRs+Welcome+%7C+Communities+%7C+Code+is+Law" alt="Typing animation" />
</p>

> **Crime · street · cybercrime monitoring — Europe**
> *"United in diversity"*

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-green.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Flask](https://img.shields.io/badge/Flask-Web%20Panel-black.svg)](https://flask.palletsprojects.com/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-HTML%20Parser-yellowgreen.svg)](https://www.crummy.com/software/BeautifulSoup/)
[![Requests](https://img.shields.io/badge/Requests-HTTP%20Client-blueviolet.svg)](https://requests.readthedocs.io/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-orange.svg)](https://matplotlib.org/)
[![NetworkX](https://img.shields.io/badge/NetworkX-Graphs-red.svg)](https://networkx.org/)
[![OSINT](https://img.shields.io/badge/OSINT-Public%20Sources-9cf.svg)](#-description)
[![Cybercrime](https://img.shields.io/badge/Cybercrime-Monitoring-red.svg)](#-description)
[![Street Conflicts](https://img.shields.io/badge/Street%20Conflicts-Alarm-orange.svg)](#-features)
[![Threat Index](https://img.shields.io/badge/Threat%20Index-RSI%20%2F%20SMA%20%2F%20Bollinger-purple.svg)](#-crypto-style-indicators)
[![Alarm](https://img.shields.io/badge/Alarm-Sound%20%2B%20Notifications-critical.svg)](#-sound-alarm-and-conflicts)
[![SSE](https://img.shields.io/badge/SSE-Live%20Stream-informational.svg)](#-holographic-web-panel)
[![Leaflet](https://img.shields.io/badge/Leaflet-Map%202D-green.svg)](https://leafletjs.com/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Real%20Map-brightgreen.svg)](https://www.openstreetmap.org/)
[![Esri](https://img.shields.io/badge/Esri-Satellite-blue.svg)](https://www.esri.com/)
[![Heatmap](https://img.shields.io/badge/Heatmap-Density-orange.svg)](#-2d-map)
[![Clusters](https://img.shields.io/badge/Clusters-Events-yellow.svg)](#-2d-map)
[![Choropleth](https://img.shields.io/badge/Choropleth-Countries-blueviolet.svg)](#-2d-map)
[![Hotspots](https://img.shields.io/badge/Hotspots-Hot%20Zones-red.svg)](#-2d-map)
[![Timelapse](https://img.shields.io/badge/Timelapse-30%20Days-critical.svg)](#-2d-map)
[![Multi-language](https://img.shields.io/badge/Languages-FR%20%7C%20ES%20%7C%20EN%20%7C%20IT%20%7C%20DE-orange.svg)](#-languages)
[![Europe](https://img.shields.io/badge/Coverage-Europe-blue.svg)](#-description)
[![Sources](https://img.shields.io/badge/Sources-70%2B%20Media-informational.svg)](#-sources-and-categories)
[![CERT-EU](https://img.shields.io/badge/CERT--EU-Official%20Alerts-darkred.svg)](#-sources-and-categories)
[![ENISA](https://img.shields.io/badge/ENISA-Official%20Alerts-darkblue.svg)](#-sources-and-categories)
[![Europol](https://img.shields.io/badge/Europol-Official%20Alerts-navy.svg)](#-sources-and-categories)
[![NATO](https://img.shields.io/badge/NATO-Official%20Alerts-darkgreen.svg)](#-sources-and-categories)
[![Vigipirate](https://img.shields.io/badge/Vigipirate-FR%20Level%201%2F2%2F3-red.svg)](#-sound-alarm-and-conflicts)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20HTML%20%7C%20GeoJSON-yellowgreen.svg)](#-holographic-web-panel)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)](#)
[![Version](https://img.shields.io/badge/Version-3.0-blue.svg)](#)
[![Schema](https://img.shields.io/badge/Schema-v3-lightgrey.svg)](#-configuration)
[![Console](https://img.shields.io/badge/Console-CLI%20%2B%20Web-blue.svg)](#-usage)
[![Logging](https://img.shields.io/badge/Logging-File%20%2B%20SSE-lightgrey.svg)](#-architecture)

---

## 📋 Table of contents

- [Description](#-description)
- [Features](#-features)
- [Web panel](#-web-panel)
- [Installation](#-installation)
- [Usage](#-usage)
- [Languages](#-languages)
- [Sources and categories](#-sources-and-categories)
- [Architecture](#-architecture)
- [Generated files](#-generated-files)
- [Configuration](#-configuration)
- [API / Endpoints](#-api--endpoints)
- [Roadmap](#-roadmap)
- [Legal notice and ethics](#-legal-notice-and-ethics)
- [Author](#-author)
- [License](#-license)

---

## 🎯 Description

![Condor](panel.png)

**DIABOLIC EUROPE** is an **OSINT monitoring** tool written in Python that collects, classifies and visualizes public information about:

- 🚔 **Physical crime** — homicides, rapes, robberies, drug trafficking, assaults, arson, fraud…
- 🚨 **Street conflicts** — riots, brawls, shootings, attacks on law enforcement, violent protests…
- 🕷️ **Cybercrime** — ransomware, data breaches, DDoS, phishing, online scams, hacking…
- 💥 **War and hybrid threats** — military strikes, front line, sabotage, hybrid threats

The system:

1. **Scrapes** dozens of pan-European media outlets (sequential, 150+ rotating User-Agents).
2. **Classifies** each article with an anti-false-positive classifier and a **confidence score**.
3. **Merges** multiple sources (one story = several confirmed sources).
4. **Geolocates** at city or country level (deterministic jitter).
5. **Detects street conflicts** and triggers a **sound alarm** + notifications.
6. **Computes crypto-style indicators** (RSI, SMA, Bollinger, threat index).
7. **Renders** a web panel with a 2D map (dark carto, real OSM, satellite, heat, clusters).

> ⚠️ **For informational and OSINT research use on public sources only.** See [Legal notice](#-legal-notice-and-ethics).

![Condor](panel2.png)

---

## ✨ Features

### 🕷️ Robust scraping

- **v1 scraping preserved**: sequential, 150+ User-Agents, 2 tries per source then move on to the next.
- **Auto-discovery**: if a subdomain, `www` or section changes, the URL is **automatically rediscovered** (URL cache in `url_cache_eu.json`).
- **Per-source budget**: `PRESUPUESTO_FUENTE = 90s` — no single source blocks the full scan.
- **DNS cache** (10 min) + per-host courtesy (`_cortesia`) to avoid hammering.
- **RSS support** on sources that expose it (avoids HTML when a feed exists).
- **Conservative retry** (no `Retry-After` so a source cannot freeze the scan).
- **Optional `robots.txt`** with `--robots`.

### 🎯 Smart classifier

- **3 sensitivities**: `amplio` (≈ v1), `equilibrado`, `estricto` — confidence thresholds 20 / 45 / 60.
- **Anti-false-positives**:
  - `_SCRUB`: neutralizes non-criminal uses of ambiguous words ("enlèvement des ordures", "vol low-cost", "incendies de forêt"…).
  - `_POLICE`, `_SPORT`, `_CULTURE`, `_LIFESTYLE`, `_ACCIDENT`, `_ADVICE`, `_VULN`: contextual filters.
  - `_FOREIGN`: discards non-European stories unless geolocation is present.
- **Confidence score** (0–100): combines title hits, police cues, geolocation, penalties.
- **Severity** (1–10) modulated by modifiers (deaths, injuries, hostages, weapons…).
- **Relevance** (0–100): severity + confidence + number of sources + freshness.

### 🔗 Multi-source merging

- The same story picked up by several outlets is **merged into a single event** with the list of confirmed sources.
- The UI shows **"Confirmed by"** with links to each original source.

### 🚨 Sound alarm and conflicts

- `UMBRAL_ALARMA = 6` — minimum severity to trigger the alarm.
- **Arm / disarm / test / mute 5 min / volume / threshold / sound / browser notification**.
- Alarm history (`alarma_hist`).
- **Official alerts** built in: CERT-EU, ENISA, NCSC UK, BSI, INCIBE, Europol, NATO, Council of the EU…
- **Vigipirate** (FR): level 1 / 2 / 3 configurable.

### 📈 Crypto-style indicators

- **RSI** (Relative Strength Index) over the daily flow.
- **SMA 7 / 30** and **Bollinger Bands**.
- **Threat index** with states: `CALM`, `WATCH`, `TENSE`, `CRITICAL`.
- **Volatility** and **signal**: `ESCALATION`, `DE-ESCALATION`, `NEUTRAL`.
- **Holt forecast** (weekly forecast).

### 🗺️ 2D map

- **Dark carto** — default dark style.
- **Real OSM** — real OpenStreetMap.
- **OSM France** — France-specific layer.
- **Carto Voyager / light** — alternative styles.
- **Satellite (Esri)** — satellite imagery.
- **Heat** — density heatmap.
- **Clusters** — event clustering.
- **Country choropleth** — map by country.
- **Hotspots** — hot zones.
- **Pulse** — pulsing street conflicts.
- **Timelapse 30d** — temporal playback.

### 🌍 Multilingual

`FR` · `ES` · `EN` · `IT` · `DE` — all UI strings translated.

### 🖥️ Holographic web panel

- Dashboard, Map, Charts, Network, Statics, Feed, Scan/Sources.
- **SSE (Server-Sent Events)** for live terminal and scan status.
- **Targeted scan**: type / country / source / category.
- **Filters**: category, severity, confidence, search, sort (date / relevance / severity).
- **Export**: JSON, CSV, HTML, GeoJSON.
- **Auto backup** and **duplicate cleanup**.

![Condor2026](scan.png)

---

## 🖥️ Web panel

### Start the server

    python Diabolic_Europe.py --web --lang en

Open `http://localhost:5016` (configurable via `PUERTO`).

### Tabs

| Tab | Content |
|---|---|
| Dashboard | KPIs: total, 7d, 30d, active sources, countries, types, average severity, cyber share, 24h conflicts, multi-source, threat index, volatility, signal |
| Map | 2D map with all layers |
| Charts | Type distribution, monthly evolution, radar, severity, weekday×type heatmap, forecast, Sankey, anomalies, trending words, type↔country network |
| Network | networkx type ↔ country graph |
| Statics | Pre-generated PNGs (matplotlib + networkx) |
| Feed | Paginated feed with filters and sort |
| Scan / Sources | Launch scan, add sources, source status, official links |

### Top bar controls

- **Scan all** / **Crime + street** / **Cyber** / **Official**
- **Stop** — halt the running scan
- **Verify sources**
- **Mute** — silence the alarm
- **Fullscreen**
- **Copy link**
- **Reset**

---

## 📦 Installation

### Requirements

- **Python 3.8+**
- `pip`

### Mandatory dependencies

    pip install flask requests beautifulsoup4

### Optional dependencies

    pip install matplotlib networkx

- `matplotlib` — static PNG charts (hexbin, heatmap, network).
- `networkx` — type↔country graph.

### Clone and install

    git clone https://github.com/condor2026/Diabolic_Europe
    cd Diabolic_Europe
    python -m venv .venv
    source .venv/bin/activate          # Windows: .venv\Scripts\activate
    pip install flask requests beautifulsoup4
    # optional
    pip install matplotlib networkx

---

## 🚀 Usage

### Interactive menu

    python Diabolic_Europe.py

### Menu options

| # | Option |
|---|---|
| 1 | 🔍 Search crimes and cybercrime |
| 2 | 📊 Full analysis |
| 3 | 📈 Patterns and trends |
| 4 | 📅 Monthly evolution |
| 5 | 🌐 Web server (map + charts) |
| 6 | 📰 Last 20 events |
| 7 | 💾 Export data (JSON/CSV/HTML/GeoJSON) |
| 8 | ✅ Verify sources |
| 9 | 📊 Distribution by type |
| 10 | 📈 Advanced statistics |
| 11 | 🧹 Remove duplicates |
| 12 | ⚡ Quick stats |
| 13 | 🧠 Analytics: alerts, trends, forecast |
| 14 | 🖼️ Generate static PNG charts |
| 0 | 🚪 Exit |

### Web server

    python Diabolic_Europe.py --web
    python Diabolic_Europe.py --web --lang en
    python Diabolic_Europe.py --web --lang fr --port 5016

### CLI scan

    python Diabolic_Europe.py --scan all          # everything
    python Diabolic_Europe.py --scan fd           # crime + street
    python Diabolic_Europe.py --scan cyber        # cybercrime
    python Diabolic_Europe.py --scan gov          # official alerts

### Other options

    python Diabolic_Europe.py --robots            # respect robots.txt
    python Diabolic_Europe.py --auto 30           # auto-refresh every 30 min
    python Diabolic_Europe.py --sensitivity strict
    python Diabolic_Europe.py --help

---

## 🌍 Languages

- `fr` — Français
- `es` — Español
- `en` — English
- `it` — Italiano
- `de` — Deutsch

Switch live from the UI or via `--lang`.

---

## 🗂️ Sources and categories

### Categories

- **Physical crime** — homicide, terrorism, rape, armed robbery, gang, kidnapping, violence, arson, drug trafficking, burglary, fraud.
- **Street conflicts** — riots, brawl, shooting, attack on law enforcement, violent protest, urban rodeo.
- **Cybercrime** — ransomware, data breach, DDoS, phishing, online scam, cyberbullying, hacking.
- **War and hybrid threats** — military strike, front line, hybrid threat.

### Source families

- **Crime / faits divers** — pan-European mainstream media across France, Spain, Italy, Germany, United Kingdom, Ireland, Portugal, Belgium, Netherlands, Luxembourg, Switzerland, Austria, Denmark, Norway, Sweden, Finland, Iceland, Estonia, Latvia, Lithuania, Poland, Czechia, Slovakia, Hungary, Slovenia, Croatia, Serbia, Romania, Moldova, Bulgaria, Greece, Cyprus, Malta, Albania, Turkey, Ukraine and Russia.
- **Cyber** — SecurityWeek, CyberScoop, Heise Security, Red Hot Cyber, Hispasec, BleepingComputer, The Record, The Register Security.
- **Official** — CERT-EU, ENISA, NCSC UK, BSI, INCIBE, Europol, NATO, Council of the EU.

Sources can be added, disabled and verified from the **Scan / Sources** tab.

---

## 🏗️ Architecture

### Main modules

- **Logging** — file handler (`diabolic_europe.log`) plus console at `ERROR` level only, keeping the terminal clean.
- **Constants** — version, port, file paths, delays, budgets, thresholds, sensitivity.
- **i18n** — `_TXT` dictionary + `TEXTOS` per language + `t(key)` helper.
- **Colour / console** — `Color` class + `cprint()` helper.
- **User-Agents** — 150+ UA list (`USER_AGENTS`) + `get_random_ua()` + `get_random_delay()`.
- **Info bus** — `emit()` writes to both the terminal and the SSE feed (`LOG`, `STATE`).
- **HTTP** — `_session()` (urllib3 Retry), `dns_ok()`, `robots_ok()`, `_cortesia()`, `fetch()`, `http_get()`.
- **Normalisation** — `norm()`, `limpiar()`.
- **Classifier** — `PALABRAS_CLAVE_CRIMEN`, `TIPOS_CRIMEN`, `_SCRUB`, `_POLICE`, `_SPORT`, `_CULTURE`, `_LIFESTYLE`, `_ACCIDENT`, `_NAV`, `_FOREIGN`, `_FRANCE`, `_INC_STRONG`, `_ADVICE`, `_VULN`, `_MOD_SEV`, `clasificar_detalle()`, `clasificar()`, `es_conflicto()`.
- **Geography** — `DEPS` (countries), `CITIES` (major cities), `geolocalizar()`.
- **Sources** — `FUENTES_BASE` (crime + cyber + official), `dep_code_fuente()`.
- **Data manager** — `GestorDatos` (load / migrate / save), `relevancia()`, `ser()`, `_csv_safe()`.
- **Scraper** — sequential scraping, auto-discovery, RSS support, per-source budget.
- **Alarm** — conflict detection, sound alarm, browser notifications, history.
- **Indicators** — RSI, SMA, Bollinger, threat index, volatility, signal, Holt forecast.
- **Web server** — Flask app, SSE endpoint, JSON API, HTML templates, map layers.
- **Exports** — JSON, CSV, HTML, GeoJSON.
- **Static charts** — matplotlib + networkx PNGs into `graficos_estaticos/`.

### Flow

1. `--scan` or the UI **Scan** button triggers a scan.
2. Each source is fetched sequentially with a 90s budget.
3. Articles are normalised and scrubbed, then classified (type, category, severity, confidence).
4. Duplicates are merged into a single event with a source list.
5. Events are geolocated (city → country fallback).
6. Street conflicts above `UMBRAL_ALARMA` raise the alarm.
7. Indicators are recomputed and exposed through the API and the UI.

---

## 📁 Generated files

| File | Purpose |
|---|---|
| `diabolic_europe.json` | Main database (events, alerts, alarm history, config) |
| `diabolic_europe_backup.json` | Automatic backup |
| `url_cache_eu.json` | URL auto-discovery cache |
| `estado_fuentes_eu.json` | Per-source status |
| `diabolic_europe.log` | Application log |
| `graficos_estaticos/` | Pre-generated PNG charts |

---

## ⚙️ Configuration

Key constants defined at the top of `DEU.py`:

| Constant | Default | Meaning |
|---|---|---|
| `PUERTO` | `5016` | Web panel port |
| `ARCHIVO_DATOS` | `diabolic_europe.json` | Main database |
| `ARCHIVO_CACHE` | `url_cache_eu.json` | URL cache |
| `ARCHIVO_ESTADO` | `estado_fuentes_eu.json` | Source status |
| `ARCHIVO_BACKUP` | `diabolic_europe_backup.json` | Backup file |
| `DIR_ESTATICOS` | `graficos_estaticos` | Static chart folder |
| `PAGINAS_BUSQUEDA` | `3` | Pages per search |
| `TIMEOUT` | `25` | HTTP timeout (s) |
| `MAX_INTENTOS` | `3` | HTTP retries |
| `INTENTOS_ESCANEO` | `2` | Tries per source |
| `DELAY_MIN` / `DELAY_MAX` | `1.3` / `3.2` | Delay range (s) |
| `PRESUPUESTO_FUENTE` | `90` | Per-source budget (s) |
| `MAX_ELEMENTOS` | `60` | Max items per page |
| `RESPETAR_ROBOTS` | `False` | Respect robots.txt |
| `UMBRAL_ALARMA` | `6` | Alarm severity threshold |
| `AUTO_REFRESH_MIN` | `0` | Auto-refresh (0 = off) |
| `SENSIBILIDAD` | `equilibrado` | Default sensitivity |
| `SCHEMA` | `3` | Data schema version |

---

## 🔌 API / Endpoints

The Flask app exposes JSON endpoints under `/api/` for the web panel. Groups include:

- **Data** — events list, single event, KPIs, statistics.
- **Events** — paginated feed with filters and sorting.
- **Scan** — trigger a scan, stop it, poll status.
- **Stream** — SSE feed for live terminal and progress.
- **Sources** — list, add, disable, verify.
- **Gov** — official alerts and Vigipirate level.
- **Alarm** — arm / disarm / test / mute / volume / threshold, history.
- **Export** — JSON, CSV, HTML, GeoJSON.
- **Static** — serve pre-generated PNG charts.
- **Health / reset** — status and reset.

---

## 🗺️ Roadmap

- [ ] Full end-to-end test suite.
- [ ] Container image (Docker) and Compose file.
- [ ] Optional Prometheus exporter for the threat index.
- [ ] GeoJSON per-event export.
- [ ] Additional language packs.
- [ ] Configurable rule set (external JSON) for the classifier.

---

## ⚖️ Legal notice and ethics

- **DIABOLIC EUROPE** only reads **public** pages and feeds.
- It does **not** bypass authentication, paywalls or `robots.txt` (unless explicitly enabled with `--robots`, in which case it honours it).
- It is intended for **OSINT research, journalism and situational awareness**.
- Users are responsible for complying with the law of their jurisdiction and the terms of service of each source.
- No warranty is provided; the authors are not liable for any misuse or for the accuracy of the collected data.

---

## 👤 Author

**Condor2026 / ClearWhiteNet**
*"United in diversity"*

---

## 📜 License

**GPL-3.0-or-later** — see [`LICENSE`](https://www.gnu.org/licenses/gpl-3.0) for details.
