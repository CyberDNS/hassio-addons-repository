# Home Assistant Add-on: Nornwatt (dev)

__This is the development channel of Nornwatt. It runs the next version while it is on trial, before it goes to the edge channel, and may be unstable. Do not use in a production environment unless you fully understand the implications.__

![Supports aarch64 Architecture][aarch64-shield] ![Supports amd64 Architecture][amd64-shield]

<p align="center">
  <img alt="Nornwatt" src="https://raw.githubusercontent.com/CyberDNS/nornwatt/be15734ff61721648f7957304df8a330bbe7f9f7/branding/nornwatt-logo-badge.svg" height="72">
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
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CyberDNS/nornwatt/be15734ff61721648f7957304df8a330bbe7f9f7/docs/images/home-dark.png">
  <img alt="The Nornwatt home page: live power flow, today's figures and savings, batteries and cars" src="https://raw.githubusercontent.com/CyberDNS/nornwatt/be15734ff61721648f7957304df8a330bbe7f9f7/docs/images/home-light.png">
</picture>

## What it does

Nornwatt is an energy manager for a home with solar panels, a battery, an electric car, a heat pump or other large
loads. It plans when each of them should run and, if you let it, controls them. It runs on your own hardware next to
Home Assistant and is not tied to any brand: no account, no cloud service, no subscription.

- **Plans ahead.** Nornwatt measures your meter, solar, batteries and chargers and forecasts prices, solar and
  consumption. Every 15 minutes an optimizer plans the coming hours and days from that: when to charge or discharge
  the battery, charge the car, run the heater or the cooler.
- **Controls your devices, or only watches.** Each device starts in observe mode and is handed over when you are
  ready. If Nornwatt stops, every device goes back to its own logic.
- **Works with what you have.** Anything Home Assistant can read or command, plus direct support for
  [SMA and Zendure batteries](https://nornwatt.com/docs/devices/batteries/),
  [openWB and OCPP chargers](https://nornwatt.com/docs/devices/chargers/),
  [Tasmota and Tibber Pulse meters](https://nornwatt.com/docs/devices/meters/),
  [Tibber and ENTSO-E prices](https://nornwatt.com/docs/tariffs/) and
  [Forecast.Solar](https://nornwatt.com/docs/forecasts/). All of it: [supported devices](https://nornwatt.com/docs/devices/).
- **Learns your house.** Consumption from Home Assistant's history, thermal models of heating and cooling, the real
  efficiency of each battery: the forecasts come from your own house.
- **Shows what it saves** against a simulated house without planning, on the same consumption, solar production and
  prices, in the app and as Home Assistant sensors.
- **Explains itself.** Every slot of the plan carries a reason per device: why it charges, discharges or holds.

## What you need

- **Home Assistant**, to run Nornwatt as an add-on. Nornwatt can also run as a container next to a Home Assistant on
  another machine.
- **A meter at the grid connection** that Nornwatt can read. This is the first device you add.
- **A tariff**: a dynamic one (Tibber, or any European day-ahead price through ENTSO-E) or fixed prices.
- For the Nornwatt entities in Home Assistant (savings, prices, the cars' weekly plans): an **MQTT broker**.

## The name

In Norse myth three **Norns** sit at the well beneath the world tree and spin the threads of fate: **Urd**, what
has been, **Verdandi**, what is coming to be, and **Skuld**, what shall be. Nornwatt looks at the energy in your
home in the same three ways and brings them together into one plan. That is what the logo shows: three threads
running into one bolt.

The dev channel tracks the release branches (`release/v…`) of [CyberDNS/nornwatt](https://github.com/CyberDNS/nornwatt) and is updated with every build of the version on trial.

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

## Release channels

| Add-on          | Stability        | Updated                                       |
| --------------- | ---------------- | --------------------------------------------- |
| Nornwatt (dev)  | Trial / unstable | with every build of the next version on trial |
| Nornwatt (edge) | Pre-release      | on every published release                    |
| Nornwatt        | Stable           | when a release is promoted after edge         |

Each channel is a separate add-on with its own configuration and data. To switch
channels without starting over, export the installation under **Settings → Backup &
move**, stop that add-on, and import the file in the other one
([Switching channels](https://nornwatt.com/docs/getting-started/switching-channels/)).

## Issues

Please open issues on the [Nornwatt project page](https://github.com/CyberDNS/nornwatt/issues).  
Do **not** open issues on this add-on repository.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
