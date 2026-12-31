# Changelog

## 0.10.0 (2026-12-31)

## Fixed

- Nornwatt no longer risks getting stuck when it shuts down or applies new settings while a request to Home Assistant is in progress, and it always hands control back to your devices on exit.
- Sync imported energy consumers at runtime.
- Development builds of the add-on now carry the number of the upcoming release, and their Home Assistant changelog lists the changes they contain.
- Stopping or restarting Nornwatt no longer waits about 10 seconds when Home Assistant's connection has gone silent, and the log now says how long each step of the stop took.
- And 5 smaller changes inside.

## What you need to do

Nothing.


## 0.8.0 (2026-12-25)

Nornwatt 0.8.0 knows what kind of day it is: home office, day off, public holiday, away or a journey, entered by hand or read from your Home Assistant calendars. Cars, consumption forecasts and charge targets follow it. The settings are rebuilt around what a device needs, with setup from Home Assistant's Energy dashboard, and Nornwatt now follows your region's currency, units, time zone and number format.

## What you need to do

For most installations: nothing. **If you use the REST API or the MCP tools in your own scripts**, change the field names with a currency in them (see "API and MCP" below); the old names are gone.

On the first start:

- Your configuration is updated automatically, with the same values: price settings lose the currency in their name (for example `price_eur_per_kwh` is now `price_per_kwh`), a time zone set on a car, learned habit or tariff moves to the new regional settings, and a car's excluded days become "away" entries in the calendar.
- Meters, PV and batteries import up to 2 years of past data once from their Home Assistant sensors. Hours Nornwatt measured itself are never replaced.
- Currency, time zone, units and country are taken from Home Assistant. Check them under **Settings → Region & language**.
- **Held for later** can show a different amount for batteries (see "Fixes"). **Saved** does not change.

To go back to 0.7.0, restore the backup Home Assistant takes before the update: 0.7.0 does not know the new names in the configuration.

## New

**Calendar and day types**
- Add the people of your household with their working days and public holidays (by country and region). A new **Calendar** page shows the day type of each person, the household and each car, and lets you change it for a day or a range, also in the past.
- **Home Assistant calendars** can fill in the day types: you choose the calendars and which events mean what, in any language.
- **Cars** learn their habits per day type, and can have a charge target per day type.
- **Journeys**: a journey in the calendar with a distance sets the car's charge target for its departure. While a car is away, nothing is planned for it until it is expected back.
- **Consumption forecasts** use the day types where that makes the forecast better, and stay as they are where it does not. The Learning page shows which.

**Settings and setup**
- Settings are in five groups with a search. Each device page has one card per topic with its live state, and expert settings in one place. A new device asks only for what is needed.
- **Setup from Home Assistant's Energy dashboard** adds grid, solar, batteries and fixed prices together. A checklist on Home shows what the plan still lacks.
- The form says what a power sensor reports right now ("Now 2.4 kW, producing"), with a switch to reverse the direction.
- A battery's minimum gain for a grid trade is chosen as Careful, Balanced, Maximum savings or an own value.
- **Colours** of groups and devices can be chosen, and are the same on every page.

**Region**
- Money is shown in your currency, and numbers, dates, times, distances and temperatures follow your region. ENTSO-E prices, the solar market value and the learned price forecast work only in euro for now.

**Forecasts and learning**
- The forecast of a heat pump follows its on/off cycle for the next hours, and shows when it will likely stop or start.
- A switch with a power sensor learns the power of its load. The rated power is then only an optional starting value.
- Heating and cooling devices learn how their drift depends on their own temperature and what each start costs. Savings and the shown forecast use this; the plan uses a simpler model so that it is ready in time (expert setting to change it).
- Uncontrolled devices show their forecast as their plan in the timelines.

## Fixes

- Savings: **Held for later** follows one rule for all devices. For batteries it is now what was paid for the energy they still hold compared with the other house.
- Savings: one time range applies to all savings views.
- Cars: the expected charge level on arrival takes off only what is left of today's use, also after a restart or when the car was not plugged in.
- Planning: a car's goal is no longer dropped because a first planning attempt ran out of time. If planning really takes too long, a separate alert says so.
- Alerts: "Planning keeps hitting its time limit" appears only when a meaningful amount is left open.
- Heating and cooling: a restart or update of Nornwatt no longer switches a device on without need.

## API and MCP

- **Breaking:** field names no longer contain a currency (`cost_eur` is now `cost`, `price_eur_per_kwh` is now `price_per_kwh`, and so on), also for recorded history. There are no aliases. The currency is in its own field, `currency`.
- New endpoints for the regional settings, the calendar and the setup; day types appear in the vehicle API and MCP tools.

## Documentation

https://nornwatt.com/docs/, with new pages for the calendar and day types, connecting calendars and the setup from Home Assistant.




## 0.7.0 (2026-12-18)

Nornwatt 0.7.0 compares your savings with several houses without Nornwatt, from no PV and no battery up to a smart wallbox, and shows what each step brought. A saving now counts only once it is realized. Cars that are not plugged in get a plan from their habits and weekly plan, and every charge-plan target shows in the car's graph.

## What you need to do

Nothing. On the first start:

- Your previous savings comparison becomes your first own **comparison profile**, with the same figures and the same Home Assistant entities. The built-in levels are added next to it.
- Every comparison profile is recomputed once with the new bookkeeping, as far back as the 5-minute history reaches (about two weeks). Figures of past days can change, and the Savings page says while a level is still being recomputed.
- Home Assistant gets savings sensors for each comparison profile. The sensor **Real savings** is now named **Settled savings**; its entity id stays the same.
- A charger's settings **Without Nornwatt** and **It starts at** are read once into the first comparison profile and are no longer shown on the charger. Change them in the comparison profiles from now on.

To go back to 0.6.0, restore the backup Home Assistant takes before the update.

## New

**Savings**
- **Comparison profiles**: compare with a built-in level (No PV/battery, PV only, PV + battery with cars charging at plug-in, cars on a night timer, cars on a smart wallbox) or with up to 5 profiles of your own. Pick one with **Compared with** in the header of Home, Savings and the device pages. Every profile is recorded all the time, so switching shows its full history.
- Your own profiles describe each device without Nornwatt: a battery for self-consumption, night charging up to a level or discharging in peak hours only; a charger with any of its behaviours or a charging window; a heating or cooling device as a plain thermostat or only in allowed hours. A new profile is filled from the history still there.
- **What each level brought**: a new panel on the Savings page stacks what PV, battery, night timer, smart wallbox and Nornwatt each added over the chosen period.
- **Savings are booked only when realized.** When one house has stored or bought energy the other will only use or buy later, the difference waits as **open money** next to the saved figure and is booked when the other house catches up. The saved figure no longer jumps when a new plan values stored energy differently.

**Cars**
- A car that is not plugged in gets an expected charging session from its driving habits, weekly plan or a day override, shown with a dashed "expected" line in its graph. Nothing is controlled until the car is really plugged in.
- Every charge-plan target in range appears in the car's graph (open diamond = weekly plan, filled = day override), with a dotted line at the charge limit. A later target above the charge limit, such as 100 % for a trip, keeps its real value: the part above the limit is charged just before departure.

## Fixes

- Savings: the comparison car's head start now stays with the car until the real car buys the matching energy, instead of being booked as a saving at unplug and bought again in the next session.
- Savings: the built-in levels were set up before the PV was known, so some were missing and "No PV/battery" counted PV. They are rebuilt once from the history.

## API and MCP

- Savings endpoints and MCP tools take a comparison profile; new endpoints and tools list the profiles and return what each level brought.
- Timeline API: `car_targets` and `car_charge_limit_pct` replace `car_target`.

## Documentation

https://nornwatt.com/docs/, with new pages for comparison profiles, open money and expected charging sessions.




## 0.6.0 (2026-12-15)

Nornwatt 0.6.0 gives the Cars, Batteries, Heating & cooling, Appliances and All devices pages the compact layout of Home, counts battery wear more realistically, and makes the savings figures more accurate. Planning no longer fails when a car is just below its charge limit.

## What you need to do

Nothing. On the first start:

- The recorded savings are recomputed once with the corrected bookkeeping, as far back as the 5-minute history reaches (about two weeks). Figures of past days can change.
- Each battery gets two new settings with defaults: **Capacity left after the rated cycles** (70 %) and **Minimum gain per stored kWh for a trade** (0.05 EUR). Check them on the battery's page if your battery's datasheet says otherwise.
- If your configuration still has the advanced setting `outlook_price_margin`, it now has no effect and is reported with a warning. You can remove it.

To go back to 0.5.0, restore the backup Home Assistant takes before the update.

## New

**Pages**
- Cars, Batteries, Heating & cooling and Appliances: one compact row per device as on Home, a **Coming next** list for that group, then its timeline and what it saved. Each device's own page keeps the details (day strip, weekly plan, plan cards).
- Cars: **Charge now** asks for the target first and turns into **Stop** while force charging. The guest car has its own row whenever a charger exists.
- Batteries: the value of stored energy for planning is now edited on the battery's own page, next to the price paid.
- All devices: the same group cards and rows as Home, with new rows for solar, chargers and meters.
- Device pages (battery, car, heating or cooling device) show the savings timeline of that device with the figures for today, 3 and 7 days.

**Batteries**
- Wear counts only the capacity a battery loses over its rated cycles, not its whole purchase price. A new minimum gain per stored kWh keeps the plan from trading grid energy for gains too thin to pay off. PV surplus is never charged that margin.

**Plan**
- A reason that points to a later price names the day from today ("tomorrow", a weekday) and says when that price is only estimated. The price lane continues to the moment the reason names, with the range of an estimated price.
- New advanced setting `estimated_price_caution` (off by default) to plan battery purchases cautiously on estimated prices.

**Price forecast**
- New warning "Price outlook missing" when a spot price forecast is configured but the plan has no outlook beyond the published prices.

## Fixes

- Planning: a plugged-in car that dropped just below its charge limit made every planning run fail, and after 45 minutes the fail-safe released all devices. Such a car now charges what it can; if a car's goal still cannot be met, the plan leaves that goal out and says so in a warning.
- Price forecast: after a restart while ENTSO-E did not answer, the plan lost its outlook beyond 48 hours. The weather forecast is now kept across restarts and fetched even when ENTSO-E fails.
- Savings: the house "without Nornwatt" now keeps its battery at its minimum and pays for the battery's standing loss, instead of letting it run empty for free.
- Savings: energy a car charged ahead always has a value, follows the newest prices, and is no longer counted twice when its value changes.
- Savings: a recompute continues from the bookkeeping state at its start instead of starting both houses equal.
- Backup & move: an import refused as too large by something in front of Nornwatt shows a plain explanation instead of "413 Content Too Large".
- Add-on page: the logo is readable on any Home Assistant theme.

## Documentation

https://nornwatt.com/docs/, with updated pages for the reworked device pages, battery wear and estimated prices.




## 0.5.0 (2026-12-13)

Nornwatt can now control wallboxes over OCPP, move an installation between add-on channels, pay feed-in at the solar market value, and shows savings as one figure that counts energy held for later. The Plan, Savings and Learnings pages are rebuilt.

## What you need to do

Nothing. On the first start:

- The recorded savings are recomputed once with the corrected car and battery-wear bookkeeping, as far back as the 5-minute history reaches (about two weeks).
- A car without **Maximum charging power** raises an info alert asking for it. Nornwatt learns the car's power curve against that value. Old configurations still load.
- The Learnings page fills its forecast comparison from the stored plans of the last days.

To go back to 0.4.0, restore the backup Home Assistant takes before the update.

## New

**Wallboxes**
- OCPP 1.6J: Nornwatt is a local central system for wallboxes that speak OCPP (Alfen, ABL, Keba, Mennekes and others), without a cloud. Set it up under Connections → OCPP and add the new device type "OCPP wallbox". In the add-on, map port 9000 under Network first.

**Backup & move**
- Settings → Backup & move exports the whole installation (configuration, secrets, history, savings, learned models) into one encrypted file and imports it elsewhere, for example to switch from the dev to the edge add-on.

**Tariffs**
- New feed-in tariff "Solar market value (ENTSO-E)": feed-in is paid at the month's market value of solar power, computed from ENTSO-E data, with optional zero payment at negative spot prices.

**Savings**
- One figure, **Saved**, on Home and Savings: the booked result plus what the plan expects from the energy the house holds for later in batteries, cars and heating or cooling. A day that charges for tomorrow no longer reads as a loss.
- Savings page: a timeline of what was saved, with lanes for the energy held for later, next to "Where it comes from" and the figures for today, 3 and 7 days.

**Pages**
- Plan: one house timeline with lanes for household and solar, batteries, cars, heating and cooling, a "Coming next" list of every planned change with its reason, and the planned saving per day. Estimated prices show the range where 8 of 10 real prices landed.
- Learnings: opens with how well the forecasts work, comparing forecast and reality for prices, solar and consumption over 7, 14 or 30 days, and for forecasts made up to several days ahead. The learned models are in a section below.

**Cars**
- New alert "‹car› is not charging", pushed to the phone, when a plugged-in car that should charge draws no power for 10 minutes.
- Home warns when a car will miss its target, with the shortfall in percent.

## Fixes

- Cars: "Charge now" and disabling a car failed with an Internal Server Error.
- Cars: the planned charge level now ends at the target when the charging starts late, and Home shows a charging car's power and its "Charging" badge.
- Cars: a car that moves from one charging phase to the next no longer reads "starts charging". The same applies to batteries.
- Savings: a car that stays plugged in past its deadline no longer cancels what it charged ahead.
- Savings: battery wear is booked when the stored energy is used, not when the battery charges.
- Learning: a car's power curve is learned against the car's own maximum and notices a car that takes a little less than requested. A battery whose charging slows down within a 5 % step is learned correctly.
- Planning: energy left in a battery at the end of the plan is valued at what it cost plus wear, which cycles the batteries a little less.

## Documentation

https://nornwatt.com/docs/, with new pages on the OCPP wallbox, the solar market value and switching channels.




## 0.4.0 (2026-12-10)

Nornwatt now learns how your cars are driven and plans them over several days, estimates electricity prices beyond the published ones and plans the days after along, and can test a device before it takes control of it.

## What you need to do

Nothing. On the first start:

- Your tariffs are converted to the new form: each tariff is now either a purchase or a feed-in tariff, and the meters say which ones apply. Nornwatt rewrites `config.yaml` once and keeps a copy of the old file in `config_backups/`. Every device pays the same prices as before.
- The savings recorded so far are recomputed once with the corrected battery bookkeeping, as far back as the 5-minute history reaches (about two weeks).
- Learned driving habits are used for planning by default once a car's habits are confident (after 14 days). To keep planning a car only on your weekly targets, turn off **Plan with the learned driving habits** in the car's settings.

To go back to 0.3.0, restore the backup Home Assistant takes before the update: 0.3.0 does not read the converted tariffs.

## New

**Cars**
- Nornwatt learns each car's driving habits: how much it uses per weekday, when it leaves and comes back, and how likely it is plugged in in the evening.
- It plans a car over several days: every target of the week, the usual trips in between and a reserve on arrival in one plan, so a cheap night can charge for a later day. A car that is away is planned for when it is expected back.

**Prices and the days ahead**
- A learned spot price forecast (new forecast type, needs an ENTSO-E token) estimates the prices for the 4 days after the published ones, with a band, instead of repeating the last day. It has its own page on the Learning page.
- With the price forecast, the plan looks on beyond its horizon (up to 5 days, in hourly steps): a deadline days ahead, or a cheap weekend, is taken into account now. The Plan page shows it as "Outlook".

**Devices**
- Self-test: before you hand a device over from observe mode to control, Nornwatt can check that it reacts as expected (battery charge and discharge, charger currents, switch on and off) and reports wrong direction, wrong scale or no reaction. The hand-over asks when a device is untested or failed its last test.
- Power by state of charge: Nornwatt learns how much power a battery or car really takes and gives near full and near empty. Set **Power used for planning** to *Learned power curve* to plan with it.
- Zendure: the battery's own calibration charge is recognised, planned and booked in both houses, so it is no loss in the savings and raises no false alert.

**Tariffs**
- Purchase and feed-in tariffs are separate, so a fixed purchase price with spot-based feed-in is possible. The meters carry the tariffs, a device takes those of the meter it sits behind and can override them. Settings → Tariffs has a section for each.

**Pages**
- Home: a status glance with the device cards, one house timeline (past, plan and outlook, consumption by purpose, battery, prices), Today so far with the saving over 3, 7 and 30 days, and the energy flows as two bars.
- Device and group pages: one timeline with past, now, plan and outlook; group pages show a lane per device on a shared time axis.
- Savings: the planned saving per battery, car and device, and each day broken down per device.
- Batteries: what the stored energy was paid for next to its value for planning.
- Thermal models: the error when predicting 2 hours ahead.

**Planning**
- Plans are found faster: the optimizer stops once a plan is within 1 cent of the best one and starts from the previous plan.

## Fixes

- ENTSO-E: the tariff read the wrong one of two price series for DE-LU and AT; it now reads the public day-ahead price.
- Savings: a battery's own use is paid as it happens, unexplained jumps of its state of charge no longer fall on the real house alone, and battery wear is part of the batteries' saving.
- Cars: a car counts as plugged in after a trip unless it rarely is, so it no longer charges ahead on an expensive night.
- Learning: a device's history starts at its first reading (the household baseline was learned far too low), and days with energy use count as driven.
- The learned PV forecast keeps its weather archive on disk and stays within Open-Meteo's request limit.
- Plan explanations: storing PV surplus while only a separately billed heat pump imports is no longer called "charging from grid".

## Documentation

https://nornwatt.com/docs/, with updated pages on tariffs, devices and the Home page.




## 0.3.0 (2026-12-01)

Nornwatt now tells you when something is wrong, the household baseline is a device of its own, and the savings compare each device with its own behaviour without Nornwatt.

## What you need to do

Nothing. On the first start:

- An existing household baseline (a consumer whose learned forecast subtracts `auto`) becomes the new built-in baseline device. Your `config.yaml` is not rewritten.
- The savings recorded so far are recomputed once with the new comparison, as far back as the 5-minute history reaches (about two weeks). The Savings page names the recomputed period.

## New

**Health checks and alerts**
- Nornwatt checks itself every 30 seconds: devices that do not answer or do not follow their setpoint, the Home Assistant and MQTT connections, failed or outdated plans, missing prices or PV forecast, SoC jumps, the fail-safe release.
- Alerts show on the new Alerts page and in the status bar, as Home Assistant notifications that disappear when the problem is gone, optionally as a push message to your phone, and as MQTT entities. Settings → Alerts.

**Household baseline as a built-in device**
- A house with a meter gets the baseline automatically: the consumption behind the meter minus every device that is forecast or planned on its own. It now has its own live value, history and learning, also for loads that are not Home Assistant sensors (a charger over MQTT).

**Savings**
- Each battery and charger has a setting for what it would do without Nornwatt (for a charger: at once when plugged in, from solar surplus, from a set time, …). The savings compare against that.
- A planned saving next to the realized one: what the current plan expects of the hours to come, per day, and what the day-ahead plan expected of each day.
- What a battery leaves at the meter while regulating is measured and counted in the house without Nornwatt too.

**Pages**
- Home: consumption by purpose, grid energy per tariff and an energy-flow diagram.
- Device pages in the order of time (now, future, past); heating and appliances pages with today's energy per device.
- Support page: an anonymised, encrypted support bundle and a pre-filled GitHub issue.

**Plans**
- Every plan keeps the optimizer's inputs, so past plans can be replayed.
- Batteries: a fixed loss while converting, measured from the battery-side power where the battery reports it.

## Fixes

- A battery's discharge never exceeds the load, and follows a load drop instead of switching off.
- SMA Sunny Boy Storage: charge setpoints at the AC connection; commands repeated every 2 minutes.
- Cars: after a restart the SoC estimate is rebuilt from the charger's history.
- Thermal loads: minimum run and off times in hours, the control loop's hold is planned, no daily thermostat resync.
- Power charges: a later month in the plan starts from this month's peak.
- Savings: battery resyncs only at a shared SoC limit and with the real ledger's cost; recomputes include the thermal loads.
- The API server stops cleanly (open requests and MCP streams end at once).
- Plan explanations: a battery's hold reason compares per kWh stored and names its standby use.

## Documentation

https://nornwatt.com/docs/, with a new page on alerts.




## 0.2.0 (2026-11-28)

Energy Assistant is now **Nornwatt**, and this release is the largest so far: a full web UI with configuration in the browser, a new device model, control you switch on per device, and savings measured against a simulated house without planning.

## Before you update

- **New name, new add-on.** Home Assistant treats Nornwatt as a new add-on, so the configuration and history of Energy Assistant do not move by themselves. See [Moving from Energy Assistant](https://github.com/CyberDNS/nornwatt/blob/main/docs/installation.md#moving-from-energy-assistant).
- **New configuration format.** Everything in the house is now one entry of a flat `devices:` list with a `category`; the `assets:` and `topology:` sections are gone. Start from [`config.yaml.example`](https://github.com/CyberDNS/nornwatt/blob/main/config.yaml.example), or add your devices in the new Settings pages.
- **New entity names in Home Assistant**: `…nornwatt…`, for example `sensor.nornwatt_electricity_price`. Update automations and dashboards.

## New

**Configure in the browser**
- Settings pages for devices, tariffs, forecasts, connections and secrets. Changes are checked and applied without a restart; your comments in `config.yaml` are kept.
- Starts without a configuration file. As an add-on it connects to Home Assistant by itself.
- A mistake in the configuration no longer stops Nornwatt: it starts, lists the problems and lets you fix them in the UI.
- Presets for common Home Assistant integrations (openWB, Wallbox, go-e, Huawei LUNA2000, SolarEdge, thermostats, hot-water tanks).

**New web UI**
- Home with the live power flow, today on one timeline and what the plan does next. A page per device with its plan, history, savings and what was learned.
- The plan explains itself: a reason per device and slot.
- Full-screen mode inside Home Assistant, light and dark theme.

**Control and safety**
- New devices start in observe mode: Nornwatt plans them and shows what it would do and save, and sends nothing until you switch control on.
- When Nornwatt stops, loses its plan or its control loop hangs, every device is released back to its own operation.
- A limit for the grid connection, and power charges (Luxembourg's reference power, Flanders' capacity tariff) in the plan.

**Devices**
- Any battery, charger, thermostat, switch, car or sensor that Home Assistant has, by configuration.
- Directly, without Home Assistant in between: SMA Sunny Boy Storage (Modbus), Zendure (cloud or local MQTT), openWB (MQTT), Tasmota reading heads and plugs, Tibber Pulse on the local network.
- Cars are devices of their own with charging sessions, a charger selector and guest cars.
- Thermal loads (cooler, heater, hot-water tank) kept between two thresholds and run at the best time.

**Tariffs and forecasts**
- ENTSO-E day-ahead prices with your own fees, taxes and markup: any dynamic tariff in Europe.
- Time-of-use tariffs by time of day, weekday and season, also on top of another tariff.
- A PV forecast learned from your own production, and Forecast.Solar without a detour.

**Savings and learning**
- Savings are measured against a simulated house without planning, on the same consumption, solar production and prices, with a panel per battery, car and thermal load.
- Battery wear counts as a cost.
- Learned: consumption per consumer and the household baseline, thermal models, and each battery's efficiency and self-consumption.
- A device's past data can be imported from Home Assistant, so learning does not start from zero.

**Access from outside**
- Read-only REST API and MCP endpoint behind a token.

## Fixes

- Batteries stay on the plan, and planned grid charging is delivered in full.
- Planning runs are aligned to slot boundaries.
- A failing device no longer stops the control of the others.
- SMA: discharging reaches its setpoint despite the inverter's own draw.
- Prices beyond the published ones are estimated from the latest complete day, damped, so a guessed peak no longer makes the plan hold energy for a day.

## License

Nornwatt is now licensed under the Apache License 2.0.




## 0.1.3 (2026-11-01)

## New

- **ioBroker authentication.** If you enable authentication in the ioBroker simple-api adapter, you can now give Nornwatt the credentials. Add `username` and `password` to the `iobroker:` section of your config (store them in `secrets.yaml` and reference them with `!secret`). They are sent as HTTP Basic auth. Without credentials, nothing changes.
- Setting only one of username/password, or combining them with `api_token`, is rejected with a clear error instead of silently picking one.

## Fixes

- The `control_storage.py` helper script now understands `!secret` values in the config.




## 0.1.2 (2026-11-01)

## Fixes

- **No more crash when ioBroker is briefly unreachable.** Previously, if ioBroker went away while Nornwatt was running (for example during a "update all containers" on Unraid), a failed command to the inverter could stop the whole application. Control and planning now log a warning and retry on the next cycle.
- **EV charging:** more reliable catch-up of missed deadlines (only if the car was plugged in when the deadline passed, no phantom resumed charging, safety margin on the feasibility check) and earlier slots are preferred among equally priced ones in phase 1.
- **Planner:** correct handling of slots overlapping the forced EV window, no grid import in PV-labelled EV slots, and only the remaining part of the first slot is planned.
- **Database size:** old history is now purged and space reclaimed in the background in batches, so the database no longer grows without limit and startup is not blocked.

## Improvements

- The planner now logs the achieved MIP gap and whether the time limit was hit.
- Extra diagnostic logging for EV charging decisions.




## 0.1.1 (2026-08-09)

## What's Changed
* fix(docker-publish): strip the leading v from the immutable image tag by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/32


**Full Changelog**: https://github.com/CyberDNS/nornwatt/compare/v0.1.0...v0.1.1



## 0.1.0 (2026-08-09)

## What's Changed
* feat(ci): add containerization, GHCR publish workflow, and HA add-on release model by @CyberDNS with @Copilot in https://github.com/CyberDNS/nornwatt/pull/1
* fix(docker): add README.md to builder stage COPY before package install by @CyberDNS with @Copilot in https://github.com/CyberDNS/nornwatt/pull/2
* fix(docker): add native build toolchain to builder stage and PR build validation for ARM by @CyberDNS with @Copilot in https://github.com/CyberDNS/nornwatt/pull/3
* feat(ci): add release automation and HA add-on sync workflows by @CyberDNS with @Copilot in https://github.com/CyberDNS/nornwatt/pull/4
* fix(sync-hassio-addons): dynamically detect target repo default branch instead of hardcoding "main" by @CyberDNS with @Copilot in https://github.com/CyberDNS/nornwatt/pull/5
* feat: enhance Home Assistant integration with configurable paths and … by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/6
* feat: update configuration paths and enhance fallback mechanisms for … by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/7
* feat: improve database error handling and update configuration paths … by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/8
* feat: simplify database error handling and remove fallback path logic… by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/9
* feat: add liveness probe endpoint for container health checks by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/10
* Feat/tweaking control loop by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/11
* fix: update fetch API calls to remove leading slash for correct endpo… by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/12
* feat(storage): add ledger history table and methods for appending and… by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/13
* feat(control): add market price calculation based on PV and grid powe… by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/14
* Add realtime MILP optimizer for storage control setpoints by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/15
* Refactor control modes and update tariff handling by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/16
* feat(market): implement detailed market price breakdown per tariff zone by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/17
* feat(control): clamp discharge capacity at minimum SOC and optimize g… by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/18
* feat(control): enforce SoC limits for charging and discharging decisions by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/19
* Feat/ledger issue by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/20
* feat: include frontend assets in Docker build and update path resolution by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/21
* fix: update import paths to use relative paths instead of absolute paths by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/22
* fix: update import path in LiveView.js to use relative path by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/23
* feat: add MQTT support for EV charging entities and configuration by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/24
* feat: implement staging and overriding functionality for EV targets i… by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/25
* feat(threshold): add threshold-controlled device support by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/26
* Feat/some uiupdates by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/27
* Add unit tests for EV control and OpenWB MQTT plugin by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/28
* Feat/charge plans by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/29
* fix: prevent unintended commands before the first optimization plan by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/30
* feat(release): switch edge/prod from tag-format branching to a promotion model by @CyberDNS in https://github.com/CyberDNS/nornwatt/pull/31

## New Contributors
* @CyberDNS with @Copilot made their first contribution in https://github.com/CyberDNS/nornwatt/pull/1
* @CyberDNS made their first contribution in https://github.com/CyberDNS/nornwatt/pull/6

**Full Changelog**: https://github.com/CyberDNS/nornwatt/commits/v0.1.0