# SmartHCPV

Edge monitoring platform built on the same architecture as [`mdistrl4`](https://github.com/smartsenseia/mdistrl4). It acquires process data over **Modbus RTU / serial**, computes performance indicators, runs **SOM-based anomaly detection**, raises **GPIO alarms**, and serves everything through a **FastAPI** backend and a **React** dashboard.

This repository is an earlier snapshot of that stack (first commit: October 2026). The later `mdistrl4` adds an IP camera (RTSP) view and further refinements.

## Features

- Modbus RTU and USB serial data acquisition (`ALGORITHMS_AND_DATA/connection.py`, `Config_modbus.py`, `Config_serial.py`)
- Online indicators: permeate flux (`FP`), Gained Output Ratio (`GOR`), Specific Energy Consumption (`SEC`) and thermal power (`CALOR`)
- Self-Organizing Map inference service (`SOM.py`) with trained artifacts in `MODEL/`
- Limit-based alarms on GPIO (`alarm_gpio.py`)
- FastAPI backend with SQL storage and authentication
- React + TypeScript dashboard (telemetry, alerts, login)
- Docker deployment (frontend on nginx, backend, worker) and optional Cloudflare Tunnel

## Repository layout

| Path | Content |
|---|---|
| `main.py` | Orchestrator: acquisition loop, indicators, SOM, API, tunnel |
| `ALGORITHMS_AND_DATA/` | Indicators, communication settings, SOM, alarms, tests |
| `FASTAPI/` | Backend API |
| `REACT/frontend/` | Dashboard |
| `DOCKER/`, `docker-compose.yml` | Containers |
| `tmux.sh`, `readme_tmux.txt` | tmux startup |

## Running

```bash
docker compose up -d --build
```

or

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py
```

## Author

Ramon de Paoli Mendes, PEM/COPPE/UFRJ
