# vag-obd-pids

PID and DBC definitions plus a small Python reader for live sensor data on VAG
MQB-platform cars (VW, SEAT, CUPRA, Škoda) over an ELM327 adapter.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Why this exists

The tools that expose MQB live data properly are subscription-based and closed.
The free alternatives on GitHub have been unmaintained since 2023 and still
carry wrong scaling factors for MQB, so people read plausible-looking but
incorrect values. This repo is the opposite: every PID has a documented
scaling source, and wrong numbers get fixed instead of ignored.

It is not a scan tool. It reads data, it doesn't code, adapt or clear faults.

## Status

| Module      | PIDs verified | Scaling source                     |
|-------------|---------------|------------------------------------|
| Engine      | 131           | factory repair docs, CAN recordings |
| Transmission| 38            | factory repair docs                |
| HVAC        | 45            | CAN recordings, cross-checked       |

Total: 214. Everything else is unverified and lives in `pids/INDEX.md` marked
as `TODO`.

## Requirements

- ELM327-compatible adapter (USB or Bluetooth; cheap clones work, see
  `docs/adapter-setup.md` for the settings that matter)
- Python 3.10+
- A car you own or have access to

## Install

```bash
pip install vag-obd-pids
