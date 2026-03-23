# Agent Monitoring System

A complete multi-agent monitoring system that watches real-time data feeds and encodes observations into fixed-size binary for efficient transmission.

## Agents

| Agent | Domain | Data Source | Interval |
|-------|--------|------------|----------|
| Weather | nature | Open-Meteo | 5 min |
| Earthquake | nature | USGS | 2 min |
| Crypto | market | CoinGecko | 1 min |
| News | geo/health | BBC RSS | 3 min |
| Science | science | arXiv | 10 min |

## How It Works

Each agent collects data from its source, encodes observations into exactly **2,556 bytes** using [bytepack](https://pypi.org/project/bytepack/), and transmits them. Binary encoding provides:

- **20x compression** vs JSON
- **Fixed size** — predictable bandwidth
- **25% noise tolerance** — survives network issues
- **Transport-agnostic** — HTTP, WebSocket, UDP, raw TCP

## Install & Run

```bash
pip install -r requirements.txt
python monitor.py
```
