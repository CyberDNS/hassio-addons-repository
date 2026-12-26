# Changelog

## 4.3.0 (2026-12-26)

## ✨ Support for the CO detector

Lupusec CO detectors (type 13) now show up in Home Assistant as their own device with a **carbon monoxide** binary sensor (#82).

- The sensor switches to **on** as soon as the panel reports an alarm for the detector, and is **off** otherwise.

### ⚠️ Please help testing
The alarm state is **not yet confirmed on real hardware**. Please don't rely on the sensor in Home Assistant for your safety until it is.

If you own a CO detector, please tell us in #82 whether the sensor appears and whether it reacts to the detector's test button (this may trigger your alarm system, including the siren). The diagnostics zip (**Open Web UI** of the add-on), downloaded while the alarm is active, helps a lot. Never test with real carbon monoxide.

**Full Changelog**: https://github.com/CyberDNS/Lupusec2Mqtt/compare/v4.2.1...v4.3.0




## 4.2.1 (2026-12-10)

## 🛠️ Values are kept when the panel stops reporting them

After the Lupus firmware update **HPGW-MAX2 0.0.3.7M**, the panel no longer reports the mode and setpoint of radiator thermostats (type 79) in its device list (#112). Until now Lupusec2Mqtt then published an empty mode and a setpoint of `0`. Because these messages are retained, this also wiped the last mode on the MQTT broker, and after a Home Assistant restart the climate entity stayed `unknown`.

- When the panel's response holds no value for a thermostat's mode, setpoint or current temperature, Lupusec2Mqtt now **keeps the last value** and leaves the retained message on the broker alone. The log shows one warning per value ("no value in panel response, keeping last value") and an info line when the value comes back.
- The same applies to the temperature, humidity, power and energy sensors: no more `0` readings when the panel response is incomplete.
- The thermostat's current temperature is also read from `deviceGet` (`temp`) when the device list's status does not contain it.

### Diagnostics
- The diagnostics download (**Open Web UI** of the add-on) now also contains the raw panel responses `deviceListGet.raw.json` and `deviceGet.raw.json`, with every field the panel returns. Please attach this zip when you report a device that is not shown correctly (remove names you do not want to share).

### Known limitation
- On firmware HPGW-MAX2 0.0.3.7M, the thermostats' mode and setpoint are still not read from the panel; this release only stops them from being overwritten. Support for the new firmware follows once we know where the panel now exposes these values (#112).

**Full Changelog**: https://github.com/CyberDNS/Lupusec2Mqtt/compare/v4.2.0...v4.2.1




## 4.2.0 (2026-11-13)

## ✨ Sensors and switches as their own devices in Home Assistant

Every Lupusec sensor and switch now shows up in Home Assistant as its **own device**, connected via the **Lupusec** alarm central (MQTT sub-devices / `via_device`).

- Entities of the same physical device are grouped, e.g. a power switch with its **Power** and **Energy** sensors, or a climate sensor with **Temperature** and **Humidity**.
- The alarm areas and alarm status sensors stay on the **Lupusec** central device, whose model now shows the supported centrals (XT1 Plus / XT2 / XT2 Plus).
- Each device shows its type as model (e.g. *Motion Detector*, *Door/Window Contact*, *Power Switch Meter*).
- Entity names no longer repeat the device name (e.g. *Switch Aquarium Power* instead of *Lupusec Switch Aquarium - Power*).

### Upgrade notes
- Existing entities and their entity IDs are kept — they simply move from the single "Lupusec" device to their new devices.
- If you have **device-based** automations (device triggers/conditions/actions) that reference the old "Lupusec" device for a sensor or switch, re-select the new device for those.

**Full Changelog**: https://github.com/CyberDNS/Lupusec2Mqtt/compare/v4.1.3...v4.2.0




## 4.1.3 (2026-09-13)

## What's Changed
* fix: enhance unauthorized retry policy to handle HTML login responses by @CyberDNS in https://github.com/CyberDNS/Lupusec2Mqtt/pull/108


**Full Changelog**: https://github.com/CyberDNS/Lupusec2Mqtt/compare/v4.1.2...v4.1.3



## 4.1.2 (2026-08-09)

## What's Changed
* Add device wrapping for switches, lights, and switch sensors by @CyberDNS with @Copilot in https://github.com/CyberDNS/Lupusec2Mqtt/pull/101
_If you are migrating from a previous version, delete the discovery config from MQTT (e.g. using MQTT Explorer or another tool of your choice) and restart the add-on._

**Full Changelog**: https://github.com/CyberDNS/Lupusec2Mqtt/compare/v4.1.1...v4.1.2



## 4.1.1 (2026-08-09)

## What's Changed
* fix(lupusec): retry request when token re-authentication itself hits a 401 by @CyberDNS in https://github.com/CyberDNS/Lupusec2Mqtt/pull/106

**Full Changelog**: https://github.com/CyberDNS/Lupusec2Mqtt/compare/v2.0.0...v4.1.1



## 4.1.0

- fix: smoke detector state handling fixed

## 4.0.0

- feat: device "Lupusec" is now wrapping the entities. If you are migrating from a previous version, delete the discovery config from MQTT (e.g. using MQTT Explorer or another tool of your choice) and restart the add-on.

## 3.5.0

- feat: added thermostates (Kudos [@trashar](https://github.com/trashar))

## 3.4.2

- feat: added diagnostic data download via Open Web UI button

## 3.4.0

- feat: added water sensors (Kudos [@trashar](https://github.com/trashar))
- feat: upgraded nuget packages with vulnerabilities

## 3.3.5

- fix: incorrect injection of logger into LupusecTokenHandler

## 3.3.4
- fix: added retry get token when response is text/html (login screen)

## 3.3.3
- fix: Handle expired tokens and retry requests

## 3.3.2
- fix: Added DOORBELL status to vibration and smoke detector

## 3.3.1
- fix: Changed to Ubuntu base image to resolve TLS handshake problems

## 3.3.0
- feat: Poll frequency is now configurable in seconds

## 3.2.0
- feat: Vibration detector added
- feat: Smoke detector state publishing added

## 3.1.4
- fix: temperature sensors below 0 reported back only 0 and not the correct negative temperature

## 3.1.3
- fix: after a home assistant restart entities were not available anymore

## 3.1.2

- fix: some characters sent back from Lupusec could crash on decoding 

## 3.1.1

- feat: Changed position of response logging

## 3.1.0

- feat: Complete rewrite of device model and poll loop - could contain breaking changes!
- feat: MQTT library chenged for better reliability
- feat: Cover/Shutters added
- feat: Energy sensor added for power switches
- feat: Changed logging messages for easier debugging of problems
- fix: All motion detectors were showing up in HA as being triggered even if only one was triggered in reality

## 2.2.0

- Cover is now controllable in home assistant

## 2.1.0

- Added cover that shows current state (opened, closed and position)

## 2.0.1

 - Using the correct .NET 6 docker images for different platforms

## 2.0.0

 - Upgrade to .NET 6
 - Added alarm panel vacation mode (mapped to home 3)
 - Some changes in logging

## 1.6.0

- Added XT2 opener contact (Credits: ChrisKeck)
- Added XT2 wall switch (Credits: ChrisKeck)
- Logging ignored devices (Credits: ChrisKeck)
- Refactoring / Bugfixes / Robustness (Credits: ChrisKeck)

## 1.5.0

- Added Temperature/Humidity sensor (Credits: scaiandre)

## 1.4.1

- Added Nuki door lock (Credits: maionaise)

## 1.3.0

- Light added with possiblity to turn on and off (No hue, color, dim implemented yet)

## 1.2.0

- Power switch added with discovery, state and set
- Power switch consumption entity

## 1.1.0

- Motion sensors report now state
- Logging is now configurable

## 1.0.4

- Switched to microsoft dotnet core base image

## 1.0.3

- Additional libraries installed in docker images for ARM support

## 1.0.2

- Removed the option to override in the options (mappings). The overrides must now be done in the Homeassistant UI.

## 1.0.1

- Builds for the different platforms
- Changelog, Readme and Logo

## 1.0.0

- Initial