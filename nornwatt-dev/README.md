# Home Assistant Add-on: Nornwatt (dev)

__This is the development channel of Nornwatt. It runs a build of every merge to the `main` branch and may be unstable. Do not use in a production environment unless you fully understand the implications.__

![Supports aarch64 Architecture][aarch64-shield] ![Supports amd64 Architecture][amd64-shield]

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CyberDNS/nornwatt/56ca69b88582f867491bad5c7509b8e95caf4f52/branding/nornwatt-logo-on-dark.svg">
    <img alt="Nornwatt" src="https://raw.githubusercontent.com/CyberDNS/nornwatt/56ca69b88582f867491bad5c7509b8e95caf4f52/branding/nornwatt-logo-on-light.svg" height="64">
  </picture>
</p>

<p align="center">
  Open-source, vendor-neutral energy management for your home.<br>
  Plans your battery, car and heating around solar, prices and your household, and controls them.
</p>

<p align="center">
  <a href="https://nornwatt.com"><b>nornwatt.com</b></a> ·
  <a href="https://nornwatt.com/docs/getting-started/installation/">Install</a> ·
  <a href="https://nornwatt.com/docs/">Documentation</a> ·
  <a href="https://nornwatt.com/docs/devices/">Supported devices</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CyberDNS/nornwatt/56ca69b88582f867491bad5c7509b8e95caf4f52/docs/images/home-dark.png">
  <img alt="The Nornwatt home page: live power flow, today's figures and savings, batteries and cars" src="https://raw.githubusercontent.com/CyberDNS/nornwatt/56ca69b88582f867491bad5c7509b8e95caf4f52/docs/images/home-light.png">
</picture>

## What it is

Nornwatt is an energy manager for a home with solar panels, a battery, an electric car, a heat pump or other large
loads. It runs on your own hardware next to Home Assistant.

- **Plans ahead.** Every 15 minutes an optimizer plans the coming hours and days from price, solar and consumption
  forecasts.
- **Controls your devices, or only watches.** Each device starts in observe mode and is handed over when you are
  ready. If Nornwatt stops, every device goes back to its own logic.
- **Works with what you have.** Anything Home Assistant can read or command, plus direct support for SMA (Modbus),
  Zendure, openWB, Tasmota, Tibber and ENTSO-E prices.
- **Learns your house** and **shows what it saves** against a simulated house without planning.

The name comes from the three Norns of Norse myth, who spin the threads of past, present and future: Nornwatt
learns from what has been, measures what is, and plans what will be.

**To install and use Nornwatt, go to [nornwatt.com](https://nornwatt.com).**

The dev channel tracks the `main` branch of [CyberDNS/nornwatt](https://github.com/CyberDNS/nornwatt) and is updated on every merge to `main`.

## Getting started

1. Add this repository as a custom add-on repository in the Home Assistant UI:  
   **Settings → Add-ons → Add-on Store → ⋮ → Repositories → `https://github.com/CyberDNS/hassio-addons-repository`**
2. Install **Nornwatt (dev)**.
3. Start the add-on and open it from the sidebar (**Nornwatt**, via Ingress).
   No `config.yaml` and no access token are needed: the add-on connects to this Home Assistant
   by itself and opens on a start page. Add your devices and tariff under **Settings**.

The full guide is at [nornwatt.com](https://nornwatt.com/docs/getting-started/installation/).

## Configuration

Everything can be configured in the web UI (**Settings**). It is stored in `config.yaml` (and `secrets.yaml`) in the add-on's configuration folder (`/addon_configs/<repository>_nornwatt-dev/`), which you can also edit by hand. A mistake in the file never stops the add-on: it starts anyway and lists the problems in the web UI, where they can be fixed. See the [Nornwatt documentation](https://nornwatt.com/docs/) for the full configuration reference.

## Moving from Energy Assistant

Nornwatt is the new name of Energy Assistant. Home Assistant treats it as a new add-on
(slug `nornwatt-dev` instead of `energy-assistant-dev`), so its data does not move by itself:

1. Stop the old **Energy Assistant** add-on and install **Nornwatt (dev)**.
2. Copy `config.yaml` and `secrets.yaml` from `/addon_configs/<repository>_energy-assistant-dev/` to
   `/addon_configs/<repository>_nornwatt-dev/` (e.g. with the Samba or SSH add-on).
3. To keep the history, copy `energy-assistant.db` from the old add-on's data folder
   (`/data` inside the container, `/mnt/data/supervisor/addons/data/<repository>_energy-assistant-dev/` on the host)
   into the new one. Nornwatt renames it to `nornwatt.db` on its first start.
4. Start Nornwatt. On its first connection to MQTT it removes the old Energy Assistant
   entities from Home Assistant; the new ones are named `…nornwatt…`. Update automations and
   dashboards that used `sensor.energy_assistant_…` entities.
5. Uninstall the old add-on.

## Release channels

| Add-on          | Stability          | Updated                                    |
| --------------- | ------------------ | ------------------------------------------ |
| Nornwatt (dev)  | Nightly / unstable | on every merge to `main`                   |
| Nornwatt (edge) | Pre-release        | on every published release                 |
| Nornwatt        | Stable             | when a release is promoted after edge      |

Each channel is a separate add-on with its own configuration and data. To switch
channels without starting over, export the installation under **Settings → Backup &
move**, stop that add-on, and import the file in the other one
([Switching channels](https://nornwatt.com/docs/getting-started/switching-channels/)).

## Issues

Please open issues on the [Nornwatt project page](https://github.com/CyberDNS/nornwatt/issues).  
Do **not** open issues on this add-on repository.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
