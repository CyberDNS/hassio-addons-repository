# Changelog

## 0.15.0-dev.20270102131928 (2027-01-02)

## What is new

- Each page now opens with a short status line such as the next thing your battery or car will do, and the extra figures for experts are tucked under a "Details" link that your browser keeps open or closed as you left it.
- Pages are easier to read at a glance: explanations open from a small (i) next to what they explain, lists of planned changes show three rows with "more" for the rest, and on a phone every page fits the screen with its title shown in full.
- You can now see in Settings which internet services Nornwatt talks to for prices, forecasts and battery clouds, and the data each one gets from you.
- Every device and car now has its own details page under Learning: what Nornwatt learned about it, what it did compared with what was intended, why each coming step happens and, for batteries, what the stored energy cost. The device pages are shorter and link to it with "Details ›".
- A device can now be given a new ID in its settings, and its history, costs, savings and Home Assistant entities go with it; a renamed device found in the configuration can keep its data too, once you confirm.
- Home is much shorter now: it shows where your power comes from and goes to right now, and the coming day as the price with one line per battery, car and heating device.
- The bar at the bottom of every page now shows what your home uses and produces right now, opens with a tap to list warnings and every device drawing power, and new warnings pop up just above it instead of inside the page.
- Home now shows what Nornwatt saved over the last 30 days and its share of your electricity bill, plus one chart of the coming day with the price, what covers the house, your batteries, cars and heating or cooling, which you can read at any moment by dragging over it.
- The Savings page now shows today's energy and cost, by tariff when you have several, and the breakdown of where your energy came from and went to, with its own choice of period.
- With a flat-rate tariff Home no longer shows a price row, and with power charges the House chart shows your grid limit or this month's peak as a dashed line with anything the plan draws above it in red.
- And 4 smaller changes inside.

## Fixed

- Setting up from Home Assistant no longer suggests adding a power sensor to a battery or device that already gets its power another way. Offers that may already be set up through their own integration say so, and every offer is shown by a readable name.
- Savings no longer shows "about even" before anything has been measured: on a new installation or a new comparison profile it reads "Not measured yet" or "Measuring since …" until the first whole day is in, and the chart draws no line until then.
- On a phone, the time axis under the plan and device charts now shows times with each day named once where it starts, and the price label no longer covers the price line.
- Switching the time range on the Savings page no longer pauses for a second or two now and then.
- Picking another savings range now ends a zoom on the savings charts, and zooming or panning in time no longer shifts a chart's vertical scale.
- Messages about a single car now appear only on that car's page, not on the Plan page. When a car has no charging to do, its page says so in one short sentence.
- The bottom status bar now fits the screen, so the alerts bell and the number of alerts are always shown in full, also on narrower screens.
- Until your savings have been measured, "Held for later" shows a dash with an explanation instead of 0,00 €, on the Savings page, on Home and on device pages.
- On a phone, the time axis of the timelines now shows short marks every three hours between its time labels.
- If Nornwatt is stopped or restarted right after it starts, it now still hands your batteries and chargers back to their own control and keeps the data it has collected.
- Batteries that slow down when almost full no longer set off a false alarm, while one that really stops charging is still reported.
- Long device names are no longer truncated on a phone, and the plan's explanations on a device's Learning details page are brief, with the complete text behind an info button.
- A battery that charges slowly near full, as it usually does, no longer raises a false alert that it does not follow the plan.
- The battery's learned charging power near full no longer jumps up after a few minutes of faster charging or a wrong charge reading, so slow top-up charges no longer raise a false alert.
- Home now shows the same current price as the status bar, and the price and its bars appear as soon as they exist, without reloading the page.
- On a phone, the timeline charts no longer print the word now on top of the first chart title; the now line still shows where the present is.
- A car's planned charge level now drops after an expected trip, stays empty during its absence, and climbs while it charges, on Home, the Plan page and each car's own page.
- The Home page no longer has its own comparison chooser: it shows the comparison you pick on the Savings page.
- On Home, the price chart's numbers now follow the day's lowest and highest price, so the line uses the whole chart and its ups and downs are easier to read.
- The saving on Home now shows the amount without a plus sign, and its small curve ends in a dot marking today.
- On Home, the batteries and each car now show a value for charging above their line and for discharging below it, so a long evening discharge is no longer left without one while tiny slivers stay unlabelled.

## What you need to do

Nothing.

Commit [a072536](https://github.com/CyberDNS/nornwatt/commit/a072536009553aed4045d98a4493f2ef4f4e7be5) on `release/v0.15.0`.

## 0.14.0-dev.20270102050827 (2027-01-02)

## What is new

- Each page now opens with a short status line such as the next thing your battery or car will do, and the extra figures for experts are tucked under a "Details" link that your browser keeps open or closed as you left it.
- Pages are easier to read at a glance: explanations open from a small (i) next to what they explain, lists of planned changes show three rows with "more" for the rest, and on a phone every page fits the screen with its title shown in full.
- You can now see in Settings which internet services Nornwatt talks to for prices, forecasts and battery clouds, and the data each one gets from you.
- Every device and car now has its own details page under Learning: what Nornwatt learned about it, what it did compared with what was intended, why each coming step happens and, for batteries, what the stored energy cost. The device pages are shorter and link to it with "Details ›".
- A device can now be given a new ID in its settings, and its history, costs, savings and Home Assistant entities go with it; a renamed device found in the configuration can keep its data too, once you confirm.
- Home is much shorter now: it shows where your power comes from and goes to right now, and the coming day as the price with one line per battery, car and heating device.
- And 4 smaller changes inside.

## Fixed

- Setting up from Home Assistant no longer suggests adding a power sensor to a battery or device that already gets its power another way. Offers that may already be set up through their own integration say so, and every offer is shown by a readable name.
- Savings no longer shows "about even" before anything has been measured: on a new installation or a new comparison profile it reads "Not measured yet" or "Measuring since …" until the first whole day is in, and the chart draws no line until then.
- On a phone, the time axis under the plan and device charts now shows times with each day named once where it starts, and the price label no longer covers the price line.
- Switching the time range on the Savings page no longer pauses for a second or two now and then.
- Picking another savings range now ends a zoom on the savings charts, and zooming or panning in time no longer shifts a chart's vertical scale.
- Messages about a single car now appear only on that car's page, not on the Plan page. When a car has no charging to do, its page says so in one short sentence.
- The bottom status bar now fits the screen, so the alerts bell and the number of alerts are always shown in full, also on narrower screens.
- Until your savings have been measured, "Held for later" shows a dash with an explanation instead of 0,00 €, on the Savings page, on Home and on device pages.
- On a phone, the time axis of the timelines now shows short marks every three hours between its time labels.
- If Nornwatt is stopped or restarted right after it starts, it now still hands your batteries and chargers back to their own control and keeps the data it has collected.
- Batteries that slow down when almost full no longer set off a false alarm, while one that really stops charging is still reported.
- Long device names are no longer truncated on a phone, and the plan's explanations on a device's Learning details page are brief, with the complete text behind an info button.
- On Home, a car that is away from its charger now has a clearly dashed line again, in light and dark colours.
- A battery that charges slowly near full, as it usually does, no longer raises a false alert that it does not follow the plan.
- The battery's learned charging power near full no longer jumps up after a few minutes of faster charging or a wrong charge reading, so slow top-up charges no longer raise a false alert.
- Home now shows the same current price as the status bar, and the price and its bars appear as soon as they exist, without reloading the page.
- On a phone, the timeline charts no longer print the word now on top of the first chart title; the now line still shows where the present is.

## What you need to do

Nothing.

Commit [1fc27d8](https://github.com/CyberDNS/nornwatt/commit/1fc27d835b18df05a385faf88add017373d2db55) on `release/v0.14.0`.

## 0.13.0-dev.20270101173248 (2027-01-01)

## What is new

- Each page now opens with a short status line such as the next thing your battery or car will do, and the extra figures for experts are tucked under a "Details" link that your browser keeps open or closed as you left it.
- Pages are easier to read at a glance: explanations open from a small (i) next to what they explain, lists of planned changes show three rows with "more" for the rest, and on a phone every page fits the screen with its title shown in full.
- You can now see in Settings which internet services Nornwatt talks to for prices, forecasts and battery clouds, and the data each one gets from you.
- Every device and car now has its own details page under Learning: what Nornwatt learned about it, what it did compared with what was intended, why each coming step happens and, for batteries, what the stored energy cost. The device pages are shorter and link to it with "Details ›".
- A device can now be given a new ID in its settings, and its history, costs, savings and Home Assistant entities go with it; a renamed device found in the configuration can keep its data too, once you confirm.
- And 4 smaller changes inside.

## Fixed

- Setting up from Home Assistant no longer suggests adding a power sensor to a battery or device that already gets its power another way. Offers that may already be set up through their own integration say so, and every offer is shown by a readable name.
- Savings no longer shows "about even" before anything has been measured: on a new installation or a new comparison profile it reads "Not measured yet" or "Measuring since …" until the first whole day is in, and the chart draws no line until then.
- On a phone, the time axis under the plan and device charts now shows times with each day named once where it starts, and the price label no longer covers the price line.
- Switching the time range on the Savings page no longer pauses for a second or two now and then.
- Picking another savings range now ends a zoom on the savings charts, and zooming or panning in time no longer shifts a chart's vertical scale.
- Before anything has been measured, the Savings chart now just says "Not measured yet" instead of showing 0,00 € lines for held energy, and the chart axes show the currency once, upright.
- Messages about a single car now appear only on that car's page, not on the Plan page. When a car has no charging to do, its page says so in one short sentence.
- The bottom status bar now fits the screen, so the alerts bell and the number of alerts are always shown in full, also on narrower screens.
- Until your savings have been measured, "Held for later" shows a dash with an explanation instead of 0,00 €, on the Savings page, on Home and on device pages.

## What you need to do

Nothing.

Commit [7c32a84](https://github.com/CyberDNS/nornwatt/commit/7c32a84d4609cd2022e45a45f54d7614035bb427) on `release/v0.13.0`.

## 0.12.0-dev.20270101120810 (2027-01-01)

## What is new

- Each page now opens with a short status line such as the next thing your battery or car will do, and the extra figures for experts are tucked under a "Details" link that your browser keeps open or closed as you left it.
- Pages are easier to read at a glance: explanations open from a small (i) next to what they explain, lists of planned changes show three rows with "more" for the rest, and on a phone every page fits the screen with its title shown in full.
- And 1 smaller change inside.

## Fixed

- Setting up from Home Assistant no longer suggests adding a power sensor to a battery or device that already gets its power another way. Offers that may already be set up through their own integration say so, and every offer is shown by a readable name.
- Savings no longer shows "about even" before anything has been measured: on a new installation or a new comparison profile it reads "Not measured yet" or "Measuring since …" until the first whole day is in, and the chart draws no line until then.
- On a phone, the time axis under the plan and device charts now shows times with each day named once where it starts, and the price label no longer covers the price line.

## What you need to do

Nothing.

Commit [29efec3](https://github.com/CyberDNS/nornwatt/commit/29efec32aeca6ecaf4a54d7aa34ff05eedd77988) on `release/v0.12.0`.

## 0.11.0-dev.20261231171158 (2026-12-31)

## What is new

- Each page now opens with a short status line such as the next thing your battery or car will do, and the extra figures for experts are tucked under a "Details" link that your browser keeps open or closed as you left it.
- Pages are easier to read at a glance: explanations open from a small (i) next to what they explain, lists of planned changes show three rows with "more" for the rest, and on a phone every page fits the screen with its title shown in full.
- And 1 smaller change inside.

## Fixed

- Setting up from Home Assistant no longer suggests adding a power sensor to a battery or device that already gets its power another way. Offers that may already be set up through their own integration say so, and every offer is shown by a readable name.
- Savings no longer shows "about even" before anything has been measured: on a new installation or a new comparison profile it reads "Not measured yet" or "Measuring since …" until the first whole day is in, and the chart draws no line until then.
- On a phone, the time axis under the plan and device charts now shows times with each day named once where it starts, and the price label no longer covers the price line.

## What you need to do

Nothing.

Commit [017ea6b](https://github.com/CyberDNS/nornwatt/commit/017ea6b345bf97f5960fa931b75eddad76b20697) on `release/v0.11.0`.

## 0.10.0-dev.20261230210455 (2026-12-30)

- fix(server): bound the time spent cancelling tasks on stop and reload
- fix(devices): sync imported energy consumers at runtime
- fix(release): derive dev add-on versions from the release branch and fill its changelog
- fix(server): time each step of stop and bound the Home Assistant websocket close
- build(dev): pin ruff in the dev extra and add a documentation check script

Commit [be15734](https://github.com/CyberDNS/nornwatt/commit/be15734ff61721648f7957304df8a330bbe7f9f7) on `release/v0.10.0`.

## 0.8.1-dev.20261230120003 (2026-12-30)

Dev build from `release/v0.9.0` (commit [02b4691](https://github.com/CyberDNS/nornwatt/commit/02b46918d2b087a0fe9063d7449c3d0e0239f84d)).



## 0.7.1-dev.20261225164732 (2026-12-25)

Dev snapshot from `main` (commit [0bafbd5](https://github.com/CyberDNS/nornwatt/commit/0bafbd5a1c808f8845e783749591e6bc620e6562)).



## 0.7.1-dev.20261224063958 (2026-12-24)

Dev snapshot from `main` (commit [30d1064](https://github.com/CyberDNS/nornwatt/commit/30d1064d059edc2a2a55121c226f58888062e1f7)).



## 0.7.1-dev.20261223142658 (2026-12-23)

Dev snapshot from `main` (commit [bc7c635](https://github.com/CyberDNS/nornwatt/commit/bc7c63566c9f7f931465641d05f4035814caa487)).



## 0.7.1-dev.20261222203458 (2026-12-22)

Dev snapshot from `main` (commit [85e4800](https://github.com/CyberDNS/nornwatt/commit/85e480008d041ccf3c3641ed66199780363cefcf)).



## 0.7.1-dev.20261221091735 (2026-12-21)

Dev snapshot from `main` (commit [7225bd0](https://github.com/CyberDNS/nornwatt/commit/7225bd09c431c01b71440d6205e8bfecf4bda183)).



## 0.7.1-dev.20261221080827 (2026-12-21)

Dev snapshot from `main` (commit [1852d34](https://github.com/CyberDNS/nornwatt/commit/1852d3427247711b1d2b5d0add2ada6b0e1e10b8)).



## 0.7.1-dev.20261221080111 (2026-12-21)

Dev snapshot from `main` (commit [0eef409](https://github.com/CyberDNS/nornwatt/commit/0eef409c474bdac75a68e6a9f7130f6d9f0108ec)).



## 0.7.1-dev.20261221061721 (2026-12-21)

Dev snapshot from `main` (commit [22ccfb5](https://github.com/CyberDNS/nornwatt/commit/22ccfb515ccff7a05275af5aa10e5f5b334c946a)).



## 0.7.1-dev.20261220162440 (2026-12-20)

Dev snapshot from `main` (commit [2b29518](https://github.com/CyberDNS/nornwatt/commit/2b2951858cf9aedc3d8b7229e7c3e63a5d95d11c)).



## 0.7.1-dev.20261220153622 (2026-12-20)

Dev snapshot from `main` (commit [d44be4a](https://github.com/CyberDNS/nornwatt/commit/d44be4af383f1d654f8bd2fd1df0aff732043cb4)).



## 0.7.1-dev.20261220124416 (2026-12-20)

Dev snapshot from `main` (commit [6c6c3f6](https://github.com/CyberDNS/nornwatt/commit/6c6c3f622b42496dfad6f0093fcfc2c54d714b32)).



## 0.7.1-dev.20261220074458 (2026-12-20)

Dev snapshot from `main` (commit [527e5a4](https://github.com/CyberDNS/nornwatt/commit/527e5a4e85db68391bed8e747c40ec935391e77d)).



## 0.7.1-dev.20261219175042 (2026-12-19)

Dev snapshot from `main` (commit [535a80c](https://github.com/CyberDNS/nornwatt/commit/535a80c352a97b332029fa43e65e46d9f36d7767)).



## 0.7.1-dev.20261219091904 (2026-12-19)

Dev snapshot from `main` (commit [fabffd5](https://github.com/CyberDNS/nornwatt/commit/fabffd5e54ee9205d5b3b0cf61de81fcf3744c8f)).



## 0.7.1-dev.20261219083359 (2026-12-19)

Dev snapshot from `main` (commit [e212608](https://github.com/CyberDNS/nornwatt/commit/e212608d07e1f86ec2a13801c17c2b9691695565)).



## 0.7.1-dev.20261218194330 (2026-12-18)

Dev snapshot from `main` (commit [637f843](https://github.com/CyberDNS/nornwatt/commit/637f8431683ff3c9fe83f6e43bbf2dd1d0e64cf0)).



## 0.7.1-dev.20261218161627 (2026-12-18)

Dev snapshot from `main` (commit [a28be7e](https://github.com/CyberDNS/nornwatt/commit/a28be7e6966cd5ba6f9c3e12655957f05f098789)).



## 0.6.1-dev.20261218154420 (2026-12-18)

Dev snapshot from `main` (commit [23cc2b9](https://github.com/CyberDNS/nornwatt/commit/23cc2b90dd21c0611a3e78b2786c2fbd7522f118)).



## 0.6.1-dev.20261218135145 (2026-12-18)

Dev snapshot from `main` (commit [46c6af9](https://github.com/CyberDNS/nornwatt/commit/46c6af9bb05c75486c05460cc601754c409ec9dd)).



## 0.6.1-dev.20261218130235 (2026-12-18)

Dev snapshot from `main` (commit [4a8461b](https://github.com/CyberDNS/nornwatt/commit/4a8461b150e4c6c0e76f7b9023b8e41e93d1853e)).



## 0.6.1-dev.20261218125349 (2026-12-18)

Dev snapshot from `main` (commit [5dcda56](https://github.com/CyberDNS/nornwatt/commit/5dcda56d0e6c1841458ebb9e47f1d3b0caaf55f3)).



## 0.6.1-dev.20261218120304 (2026-12-18)

Dev snapshot from `main` (commit [0a39c8f](https://github.com/CyberDNS/nornwatt/commit/0a39c8f6442fc74b1e357ea927e9f29cb19075a5)).



## 0.6.1-dev.20261217180857 (2026-12-17)

Dev snapshot from `main` (commit [9bfac58](https://github.com/CyberDNS/nornwatt/commit/9bfac58b0a3916724693991c1072c2403fd327a8)).



## 0.6.1-dev.20261217042543 (2026-12-17)

Dev snapshot from `main` (commit [5f62f39](https://github.com/CyberDNS/nornwatt/commit/5f62f399cf79d158d3d4b90fd23a9717685341b9)).



## 0.6.1-dev.20261216193019 (2026-12-16)

Dev snapshot from `main` (commit [bbb620e](https://github.com/CyberDNS/nornwatt/commit/bbb620e5fbddcfd5bc7749bce79f7f0d1a9bd7af)).



## 0.5.1-dev.20261215192830 (2026-12-15)

Dev snapshot from `main` (commit [82eecbc](https://github.com/CyberDNS/nornwatt/commit/82eecbc96b8456e933d30c69971b3d8f67e5415e)).



## 0.5.1-dev.20261215191914 (2026-12-15)

Dev snapshot from `main` (commit [a195d90](https://github.com/CyberDNS/nornwatt/commit/a195d90dcf1ec15aac38b1ab656eae901b9ed86b)).



## 0.5.1-dev.20261215183338 (2026-12-15)

Dev snapshot from `main` (commit [657ebc7](https://github.com/CyberDNS/nornwatt/commit/657ebc7fcc0912b6e3e5a9780cc61c8678f9b459)).



## 0.5.1-dev.20261215173906 (2026-12-15)

Dev snapshot from `main` (commit [8fc763b](https://github.com/CyberDNS/nornwatt/commit/8fc763b2f96fed7e9434b928a8a4039897efa505)).



## 0.5.1-dev.20261215062855 (2026-12-15)

Dev snapshot from `main` (commit [75880a1](https://github.com/CyberDNS/nornwatt/commit/75880a17a005630c776c6be14bacc9519e8340c3)).



## 0.5.1-dev.20261215043253 (2026-12-15)

Dev snapshot from `main` (commit [200b8b8](https://github.com/CyberDNS/nornwatt/commit/200b8b8465f8f3a01365fa9ad4ebfa6bab2ec993)).



## 0.5.1-dev.20261214165452 (2026-12-14)

Dev snapshot from `main` (commit [8f72817](https://github.com/CyberDNS/nornwatt/commit/8f72817c0519808d193e0cae01beab3cb39cb3e4)).



## 0.5.1-dev.20261214164619 (2026-12-14)

Dev snapshot from `main` (commit [3868699](https://github.com/CyberDNS/nornwatt/commit/38686993bc8839c2044eac3e4f17e0fc8a334b1c)).



## 0.5.1-dev.20261214161831 (2026-12-14)

Dev snapshot from `main` (commit [efc4c30](https://github.com/CyberDNS/nornwatt/commit/efc4c30d22cd69a4cfc5ea0ad7d81930dcc8d9da)).



## 0.5.1-dev.20261214155446 (2026-12-14)

Dev snapshot from `main` (commit [f7f7a6e](https://github.com/CyberDNS/nornwatt/commit/f7f7a6e686692acc5874f49995ef1d7e61ecc9c4)).



## 0.5.1-dev.20261214150214 (2026-12-14)

Dev snapshot from `main` (commit [cb7f3f3](https://github.com/CyberDNS/nornwatt/commit/cb7f3f3bacf979321c20ddee8bcd86ebdebccc9d)).



## 0.5.1-dev.20261214041542 (2026-12-14)

Dev snapshot from `main` (commit [e890dc2](https://github.com/CyberDNS/nornwatt/commit/e890dc22ac4b66a22085347026d5963105485e34)).



## 0.5.1-dev.20261213194659 (2026-12-13)

Dev snapshot from `main` (commit [acaa5d4](https://github.com/CyberDNS/nornwatt/commit/acaa5d49d96800f9f9d6009d0bdf5d29ba835a94)).



## 0.5.1-dev.20261213125506 (2026-12-13)

Dev snapshot from `main` (commit [169ee5c](https://github.com/CyberDNS/nornwatt/commit/169ee5c7c2b4580d6cb38d3bdaefa293ea2c8ca3)).



## 0.5.1-dev.20261213123508 (2026-12-13)

Dev snapshot from `main` (commit [56ca69b](https://github.com/CyberDNS/nornwatt/commit/56ca69b88582f867491bad5c7509b8e95caf4f52)).



## 0.5.1-dev.20261213121727 (2026-12-13)

Dev snapshot from `main` (commit [c649927](https://github.com/CyberDNS/nornwatt/commit/c64992729d850909ef30cf7d30d1f45f61103bc1)).



## 0.4.1-dev.20261213113508 (2026-12-13)

Dev snapshot from `main` (commit [21b5e3d](https://github.com/CyberDNS/nornwatt/commit/21b5e3d108f23577556fb92c70a8bfb89ce0b442)).



## 0.4.1-dev.20261213111914 (2026-12-13)

Dev snapshot from `main` (commit [000a18d](https://github.com/CyberDNS/nornwatt/commit/000a18dfca840a33d979c617213c310b951218ae)).



## 0.4.1-dev.20261213100909 (2026-12-13)

Dev snapshot from `main` (commit [05b1ac2](https://github.com/CyberDNS/nornwatt/commit/05b1ac2b17abcc9f5c47060be8d27fca10432720)).



## 0.4.1-dev.20261213075908 (2026-12-13)

Dev snapshot from `main` (commit [b521d14](https://github.com/CyberDNS/nornwatt/commit/b521d1404b984535e4a651bfbf37cd53f2ea918d)).



## 0.4.1-dev.20261213042417 (2026-12-13)

Dev snapshot from `main` (commit [c4d58bc](https://github.com/CyberDNS/nornwatt/commit/c4d58bc4ace073a0223d57aed71a20384fe12623)).



## 0.4.1-dev.20261212185041 (2026-12-12)

Dev snapshot from `main` (commit [bb1c347](https://github.com/CyberDNS/nornwatt/commit/bb1c347773dd52029d74e6d0915d907fa5f3455f)).



## 0.4.1-dev.20261212133528 (2026-12-12)

Dev snapshot from `main` (commit [c547b92](https://github.com/CyberDNS/nornwatt/commit/c547b9206968eadcc3a80de698cd66b4fc39177b)).



## 0.4.1-dev.20261212122901 (2026-12-12)

Dev snapshot from `main` (commit [16a364c](https://github.com/CyberDNS/nornwatt/commit/16a364c24c9f7c803c91e696970885a1eb5f1484)).



## 0.4.1-dev.20261212043126 (2026-12-12)

Dev snapshot from `main` (commit [d90755b](https://github.com/CyberDNS/nornwatt/commit/d90755b15b1c1bc68629f00b4ec48e82106e497a)).



## 0.4.1-dev.20261211185525 (2026-12-11)

Dev snapshot from `main` (commit [89080a6](https://github.com/CyberDNS/nornwatt/commit/89080a616cd9e4575c93e477265131fe215aaafd)).



## 0.4.1-dev.20261210191626 (2026-12-10)

Dev snapshot from `main` (commit [2510c8a](https://github.com/CyberDNS/nornwatt/commit/2510c8a9cfa1b5b1c01d4fe93d8d61021124f841)).



## 0.4.1-dev.20261210080522 (2026-12-10)

Dev snapshot from `main` (commit [732659c](https://github.com/CyberDNS/nornwatt/commit/732659c5f1161f6b6c6401b2e3cfe7d321ea58ea)).



## 0.3.1-dev.20261210051608 (2026-12-10)

Dev snapshot from `main` (commit [2f0774a](https://github.com/CyberDNS/nornwatt/commit/2f0774a97ac62fd3e8d613afbeb1a683babe600a)).



## 0.3.1-dev.20261210042818 (2026-12-10)

Dev snapshot from `main` (commit [6dfa719](https://github.com/CyberDNS/nornwatt/commit/6dfa7195e966a5309bb0e0a64ca422084a6efe39)).



## 0.3.1-dev.20261209080727 (2026-12-09)

Dev snapshot from `main` (commit [276abe5](https://github.com/CyberDNS/nornwatt/commit/276abe517356aae44ca1a5f4e8837618641ff6da)).



## 0.3.1-dev.20261209040800 (2026-12-09)

Dev snapshot from `main` (commit [8d760d7](https://github.com/CyberDNS/nornwatt/commit/8d760d7cb2e10b842224490b39b8707775f3eefd)).



## 0.3.1-dev.20261209035001 (2026-12-09)

Dev snapshot from `main` (commit [0354184](https://github.com/CyberDNS/nornwatt/commit/0354184086b871b8193921dddfdac213f76faf96)).



## 0.3.1-dev.20261209020916 (2026-12-09)

Dev snapshot from `main` (commit [9588bd6](https://github.com/CyberDNS/nornwatt/commit/9588bd6aa6c1292237d2bcec3bb9c0b18b34bcb6)).



## 0.3.1-dev.20261208195538 (2026-12-08)

Dev snapshot from `main` (commit [0581efc](https://github.com/CyberDNS/nornwatt/commit/0581efcb411ef77916ac35ff21a1ef106427df7f)).



## 0.3.1-dev.20261207202351 (2026-12-07)

Dev snapshot from `main` (commit [3e6183b](https://github.com/CyberDNS/nornwatt/commit/3e6183b74cfb2a1634f0d6d21383c1e52ca08c0e)).



## 0.3.1-dev.20261206182544 (2026-12-06)

Dev snapshot from `main` (commit [ca803aa](https://github.com/CyberDNS/nornwatt/commit/ca803aabfa8538ae7b2c0c1758cd295d602e49c9)).



## 0.3.1-dev.20261206160918 (2026-12-06)

Dev snapshot from `main` (commit [ead1b8f](https://github.com/CyberDNS/nornwatt/commit/ead1b8f80c9697fcca582140fb1824e815077d1b)).



## 0.3.1-dev.20261205195527 (2026-12-05)

Dev snapshot from `main` (commit [851263c](https://github.com/CyberDNS/nornwatt/commit/851263cac7761b839996ada7c98bd7c60b6ac243)).



## 0.3.1-dev.20261205081053 (2026-12-05)

Dev snapshot from `main` (commit [b2fb1cf](https://github.com/CyberDNS/nornwatt/commit/b2fb1cfbc66314c11376166e55ee78e7fb66355a)).



## 0.3.1-dev.20261205045856 (2026-12-05)

Dev snapshot from `main` (commit [4eb2006](https://github.com/CyberDNS/nornwatt/commit/4eb2006fd5f5584d162f462979da9b6b24850f78)).



## 0.3.1-dev.20261205044721 (2026-12-05)

Dev snapshot from `main` (commit [977bec4](https://github.com/CyberDNS/nornwatt/commit/977bec4b1bacc07811b4d35b48dae055e021f7b3)).



## 0.3.1-dev.20261205041947 (2026-12-05)

Dev snapshot from `main` (commit [ef553f7](https://github.com/CyberDNS/nornwatt/commit/ef553f7e3cce543e7c40e8993f90a96e5c280664)).



## 0.3.1-dev.20261204214540 (2026-12-04)

Dev snapshot from `main` (commit [29964f1](https://github.com/CyberDNS/nornwatt/commit/29964f137274736440e0f327907ebce1050b0468)).



## 0.3.1-dev.20261204064751 (2026-12-04)

Dev snapshot from `main` (commit [a21244e](https://github.com/CyberDNS/nornwatt/commit/a21244e8c86330a8bbb82a14ad5e2b6d06b5cb48)).



## 0.3.1-dev.20261203131802 (2026-12-03)

Dev snapshot from `main` (commit [9f3a6c6](https://github.com/CyberDNS/nornwatt/commit/9f3a6c669fca7a9d628c287e5593e5c147920a98)).



## 0.3.1-dev.20261202052006 (2026-12-02)

Dev snapshot from `main` (commit [f83cc98](https://github.com/CyberDNS/nornwatt/commit/f83cc984359c25fea7d6ceacd3ca49d272da66a1)).



## 0.3.1-dev.20261201200340 (2026-12-01)

Dev snapshot from `main` (commit [4b5efd7](https://github.com/CyberDNS/nornwatt/commit/4b5efd7ba15d2f513749570010bce4f21051301d)).



## 0.3.1-dev.20261201194800 (2026-12-01)

Dev snapshot from `main` (commit [457b6ac](https://github.com/CyberDNS/nornwatt/commit/457b6acb9abf44a70289cfc27798bc391463a7a4)).



## 0.2.1-dev.20261201171039 (2026-12-01)

Dev snapshot from `main` (commit [bc9917e](https://github.com/CyberDNS/nornwatt/commit/bc9917e34e1c669e3d3676137086a234ebd66873)).



## 0.2.1-dev.20261201062827 (2026-12-01)

Dev snapshot from `main` (commit [3b7fd6f](https://github.com/CyberDNS/nornwatt/commit/3b7fd6fd0f09a36426aac7343f7c1073c82b6395)).



## 0.2.1-dev.20261201045324 (2026-12-01)

Dev snapshot from `main` (commit [c5e6c08](https://github.com/CyberDNS/nornwatt/commit/c5e6c082eecef9b03de5be765c0ad6ed012f9493)).



## 0.2.1-dev.20261201043156 (2026-12-01)

Dev snapshot from `main` (commit [06eabd7](https://github.com/CyberDNS/nornwatt/commit/06eabd7336c0552b88458d1d2fdf9910a68d61bb)).



## 0.2.1-dev.20261130202510 (2026-11-30)

Dev snapshot from `main` (commit [1da9218](https://github.com/CyberDNS/nornwatt/commit/1da9218e52394fc9879f48365f2419105bc314e4)).



## 0.2.1-dev.20261130201226 (2026-11-30)

Dev snapshot from `main` (commit [278ef79](https://github.com/CyberDNS/nornwatt/commit/278ef79e888a2751833f80b84d3396019dded9a5)).



## 0.2.1-dev.20261130155017 (2026-11-30)

Dev snapshot from `main` (commit [092e73f](https://github.com/CyberDNS/nornwatt/commit/092e73f49dff897dd1b825d681dd20d18bf21567)).



## 0.2.1-dev.20261130131739 (2026-11-30)

Dev snapshot from `main` (commit [30f270d](https://github.com/CyberDNS/nornwatt/commit/30f270dc0c001baef31c634f81641a2e9ae313de)).



## 0.2.1-dev.20261130125223 (2026-11-30)

Dev snapshot from `main` (commit [4d91358](https://github.com/CyberDNS/nornwatt/commit/4d91358176d9fbe36ee654fecd4ef1d623e1c18d)).



## 0.2.1-dev.20261130095938 (2026-11-30)

Dev snapshot from `main` (commit [fdd02bd](https://github.com/CyberDNS/nornwatt/commit/fdd02bd8528c54fe3b15855addb8f643e00e6821)).



## 0.2.1-dev.20261130095558 (2026-11-30)

Dev snapshot from `main` (commit [911404d](https://github.com/CyberDNS/nornwatt/commit/911404d9cac8a069002f876c220168cfdc1fac80)).



## 0.2.1-dev.20261130075024 (2026-11-30)

Dev snapshot from `main` (commit [5089aad](https://github.com/CyberDNS/nornwatt/commit/5089aad93f41228ad81076cb0112595237b7e46d)).



## 0.2.1-dev.20261130052612 (2026-11-30)

Dev snapshot from `main` (commit [64d8fd1](https://github.com/CyberDNS/nornwatt/commit/64d8fd18670aab5ecbcc7a3f6296972fcd0ebcc7)).



## 0.2.1-dev.20261129144637 (2026-11-29)

Dev snapshot from `main` (commit [bcaa1ba](https://github.com/CyberDNS/nornwatt/commit/bcaa1bad7b12287960bc3717e34dd43314a1ff40)).



## 0.2.1-dev.20261129100341 (2026-11-29)

Dev snapshot from `main` (commit [746479f](https://github.com/CyberDNS/nornwatt/commit/746479fd5b3cb28ef341ca2e575f9858c3a41317)).



## 0.2.0-dev.20261129095716 (2026-11-29)

Dev snapshot from `main` (commit [5edf7f9](https://github.com/CyberDNS/nornwatt/commit/5edf7f98b524c1363bb6aa8d60fd1ad7da9ab4d5)).



## 0.2.0-dev.20261129094945 (2026-11-29)

Dev snapshot from `main` (commit [13ae8d8](https://github.com/CyberDNS/nornwatt/commit/13ae8d830605b3838e41dfc31d49833c7962e65e)).



## 0.2.0-dev (2026-11-29)

Dev snapshot from `main` (commit [85ab14d](https://github.com/CyberDNS/nornwatt/commit/85ab14df8600083243eb4c6296c632743a75011c)).



## 0.2.0-dev (2026-11-29)

Dev snapshot from `main` (commit [792e385](https://github.com/CyberDNS/nornwatt/commit/792e385b20337f9eb35a64bb011834214ce578be)).



## 0.2.0-dev (2026-11-29)

Dev snapshot from `main` (commit [8dc7cad](https://github.com/CyberDNS/nornwatt/commit/8dc7cad07666ca24a893ee5e15851678c79ffcc9)).



## 0.2.0-dev (2026-11-29)

Dev snapshot from `main` (commit [cb54dba](https://github.com/CyberDNS/nornwatt/commit/cb54dbaac257f823e201ccc3dc11ac6c6457491b)).



## 0.2.0-dev (2026-11-29)

Dev snapshot from `main` (commit [e140122](https://github.com/CyberDNS/nornwatt/commit/e14012247b0e08e0986fd3562bc8a46b15251b71)).



## 0.2.0-dev (2026-11-29)

Dev snapshot from `main` (commit [6061bd9](https://github.com/CyberDNS/nornwatt/commit/6061bd925c3bdba9a4495f393b3ca0d8f0758049)).



## 0.2.0-dev (2026-11-28)

Dev snapshot from `main` (commit [b68014b](https://github.com/CyberDNS/nornwatt/commit/b68014beb667e614cec85715213ffacca7f690ba)).



## 0.2.0-dev (2026-11-28)

Dev snapshot from `main` (commit [48cf05f](https://github.com/CyberDNS/nornwatt/commit/48cf05feaa00bbcc077d2c09ba4dd3e4501421b9)).



## 0.2.0-dev (2026-11-28)

Dev snapshot from `main` (commit [e6ea09a](https://github.com/CyberDNS/nornwatt/commit/e6ea09a794f425a18dcfd5eb9d806a5fab0386d6)).



## 0.1.3-dev (2026-11-28)

Dev snapshot from `main` (commit [f844b31](https://github.com/CyberDNS/nornwatt/commit/f844b31b51494d5e5abe680cc7dc8cf7b3c62028)).



## 0.1.3-dev (2026-11-28)

Dev snapshot from `main` (commit [6a98c56](https://github.com/CyberDNS/nornwatt/commit/6a98c56d5b74792fda080384b2f7f208c4a947d3)).



## 0.1.3-dev (2026-11-28)

Dev snapshot from `main` (commit [ff5ad83](https://github.com/CyberDNS/nornwatt/commit/ff5ad836794faeed192f5468a1d84df820b130c1)).



## 0.1.3-dev (2026-11-27)

Dev snapshot from `main` (commit [f50d69f](https://github.com/CyberDNS/nornwatt/commit/f50d69fb2c3c8f4e35a1e8789ecfe89a375dc2ff)).



## 0.1.3-dev (2026-11-27)

Dev snapshot from `main` (commit [80fbee5](https://github.com/CyberDNS/nornwatt/commit/80fbee5dc16c375db91bbc8b53a2183d727140a6)).



## 0.1.3-dev (2026-11-27)

Dev snapshot from `main` (commit [8488ca6](https://github.com/CyberDNS/nornwatt/commit/8488ca6469a8bf2278884f7b1760ad03498b21c9)).



## 0.1.3-dev (2026-11-27)

Dev snapshot from `main` (commit [b50d909](https://github.com/CyberDNS/nornwatt/commit/b50d9096bb820b3d07494fddb9ba59794af32eea)).



## 0.1.3-dev (2026-11-27)

Dev snapshot from `main` (commit [12baebc](https://github.com/CyberDNS/nornwatt/commit/12baebc237b17a20224474c4f586ff7a0b89a06a)).



## 0.1.3-dev (2026-11-27)

Dev snapshot from `main` (commit [1f6027e](https://github.com/CyberDNS/nornwatt/commit/1f6027ee753c283f92c6ecaa20879f99818a0a84)).



## 0.1.3-dev (2026-11-26)

Dev snapshot from `main` (commit [7f9bec7](https://github.com/CyberDNS/nornwatt/commit/7f9bec704a8fd2c64e5ce1cd775e62f011ae47f4)).



## 0.1.3-dev (2026-11-26)

Dev snapshot from `main` (commit [ade273f](https://github.com/CyberDNS/nornwatt/commit/ade273fb48825922dd46e5d918cc2105fdcee00e)).



## 0.1.3-dev (2026-11-26)

Dev snapshot from `main` (commit [a57fa63](https://github.com/CyberDNS/nornwatt/commit/a57fa6376839cb07ea9cd7e4fb84b0b4f16455d6)).



## 0.1.3-dev (2026-11-26)

Dev snapshot from `main` (commit [00e3f13](https://github.com/CyberDNS/nornwatt/commit/00e3f13fbc695b223b6f43e8b800ea638a3b999a)).



## 0.1.3-dev (2026-11-26)

Dev snapshot from `main` (commit [0b8ecb0](https://github.com/CyberDNS/nornwatt/commit/0b8ecb0d929923343dbe5d0239ab5ea95f26b174)).



## 0.1.3-dev (2026-11-26)

Dev snapshot from `main` (commit [2b4c7d5](https://github.com/CyberDNS/nornwatt/commit/2b4c7d5e68bb08a07aaebde1ae9a0f187b1e980d)).



## 0.1.3-dev (2026-11-25)

Dev snapshot from `main` (commit [b7ed61c](https://github.com/CyberDNS/nornwatt/commit/b7ed61c4098336f69f00b8ae12f3f9dc5cb6e6a0)).



## 0.1.3-dev (2026-11-25)

Dev snapshot from `main` (commit [6dfccfa](https://github.com/CyberDNS/nornwatt/commit/6dfccfa3817bcdebf3ec455eb7e652b605a78e68)).



## 0.1.3-dev (2026-11-25)

Dev snapshot from `main` (commit [6c9cfc1](https://github.com/CyberDNS/nornwatt/commit/6c9cfc18e641986a238102627ccf9326dceb79a7)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [70d69bd](https://github.com/CyberDNS/nornwatt/commit/70d69bd400ee00b289716f3c4c326e93350d592b)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [499f961](https://github.com/CyberDNS/nornwatt/commit/499f9617ceeb7a22a86a28db9383f97e1a23ad78)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [6d7bf67](https://github.com/CyberDNS/nornwatt/commit/6d7bf67e055abf9bc29037f0885b82cec1b58395)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [1a57ddb](https://github.com/CyberDNS/nornwatt/commit/1a57ddb88b3296e4f8c3548d14da13a6b42cabac)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [fe43098](https://github.com/CyberDNS/nornwatt/commit/fe430986eaa4312f7738816e07bcaff17d19bb40)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [8852f0a](https://github.com/CyberDNS/nornwatt/commit/8852f0a497509c64a06869812953597f8448a93c)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [de736a9](https://github.com/CyberDNS/nornwatt/commit/de736a94b54446632c9ee07a526ad793b48fc115)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [bf7db3f](https://github.com/CyberDNS/nornwatt/commit/bf7db3fcfc8311b2cc02d72c1227b3b2d9fe27c7)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [259f273](https://github.com/CyberDNS/nornwatt/commit/259f2738653991f599765c6044168acc8177bb31)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [308ad9c](https://github.com/CyberDNS/nornwatt/commit/308ad9ccfc7f7019609c7c4dcdc6e8f9fedc766f)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [c6042f8](https://github.com/CyberDNS/nornwatt/commit/c6042f80aa6b574f75825e2c67bb05fe244b8ebb)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [095e18f](https://github.com/CyberDNS/nornwatt/commit/095e18fec926228c320c4282d26417a527854fd0)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [afa908c](https://github.com/CyberDNS/nornwatt/commit/afa908cfb27ee0693c4378043ec85a53d5deb912)).



## 0.1.3-dev (2026-11-24)

Dev snapshot from `main` (commit [0491cd6](https://github.com/CyberDNS/nornwatt/commit/0491cd6368b4498c58932c538e40c4d69a2ba3fc)).



## 0.1.3-dev (2026-11-23)

Dev snapshot from `main` (commit [3fceeb8](https://github.com/CyberDNS/nornwatt/commit/3fceeb844699b34043a863cbd88ed7326b00b27f)).



## 0.1.3-dev (2026-11-23)

Dev snapshot from `main` (commit [da77a93](https://github.com/CyberDNS/nornwatt/commit/da77a93c2c5c57a6ce50dcc87c75752efd437228)).



## 0.1.3-dev (2026-11-23)

Dev snapshot from `main` (commit [e177be9](https://github.com/CyberDNS/nornwatt/commit/e177be98a270e44860ec3dbb6b874e372e2f4371)).



## 0.1.3-dev (2026-11-22)

Dev snapshot from `main` (commit [5c4e7da](https://github.com/CyberDNS/nornwatt/commit/5c4e7da00b1abd2f7598f8999cefc0641d8542b7)).



## 0.1.3-dev (2026-11-22)

Dev snapshot from `main` (commit [771be46](https://github.com/CyberDNS/nornwatt/commit/771be468194ac9ff11c479db2acc0c0bea535299)).



## 0.1.3-dev (2026-11-22)

Dev snapshot from `main` (commit [83816f6](https://github.com/CyberDNS/nornwatt/commit/83816f6476b8522ea315dd646951b932e0a19401)).



## 0.1.3-dev (2026-11-21)

Dev snapshot from `main` (commit [330fe9a](https://github.com/CyberDNS/nornwatt/commit/330fe9a8b4c3c05aadc7fb92feefff1cdc52bb53)).



## 0.1.3-dev (2026-11-20)

Dev snapshot from `main` (commit [11cd1e0](https://github.com/CyberDNS/nornwatt/commit/11cd1e0aaf933f1badf9d2cee5674c01e04a8ea5)).



## 0.1.3-dev (2026-11-19)

Dev snapshot from `main` (commit [6824c98](https://github.com/CyberDNS/nornwatt/commit/6824c98686dbfd4b3bc958c2c3d2e3d528be40e5)).



## 0.1.3-dev (2026-11-19)

Dev snapshot from `main` (commit [5e66076](https://github.com/CyberDNS/nornwatt/commit/5e6607625c53dca3972fc5dd0db57487784c0059)).



## 0.1.3-dev (2026-11-19)

Dev snapshot from `main` (commit [6b6738b](https://github.com/CyberDNS/nornwatt/commit/6b6738b7b4e0662f5660e37ffb84aeabd1bab7b8)).



## 0.1.3-dev (2026-11-19)

Dev snapshot from `main` (commit [2cd4f7b](https://github.com/CyberDNS/nornwatt/commit/2cd4f7b6a5ccdb31df925c7e6f43972b05a5c614)).



## 0.1.3-dev (2026-11-19)

Dev snapshot from `main` (commit [60ca1f1](https://github.com/CyberDNS/nornwatt/commit/60ca1f1693db8eb9c2b2363094728c7f1ea95a05)).



## 0.1.3-dev (2026-11-19)

Dev snapshot from `main` (commit [b416e61](https://github.com/CyberDNS/nornwatt/commit/b416e618eb0b5bf1f53161decea06d5e4e18ccea)).



## 0.1.3-dev (2026-11-19)

Dev snapshot from `main` (commit [50ea56b](https://github.com/CyberDNS/nornwatt/commit/50ea56b0a931ee5cb57993aec29cb92a5fa959f8)).



## 0.1.3-dev (2026-11-18)

Dev snapshot from `main` (commit [3b2c17e](https://github.com/CyberDNS/nornwatt/commit/3b2c17e7f455b7227015e62acd741e46a634d7d2)).



## 0.1.3-dev (2026-11-18)

Dev snapshot from `main` (commit [f09eb97](https://github.com/CyberDNS/nornwatt/commit/f09eb975a8b3d34361bdd3e5c8e6a6d2dd1a86fe)).



## 0.1.3-dev (2026-11-18)

Dev snapshot from `main` (commit [c7c1af1](https://github.com/CyberDNS/nornwatt/commit/c7c1af1b252043e29fa87ad7a0bbf7c632fd6508)).



## 0.1.3-dev (2026-11-18)

Dev snapshot from `main` (commit [c44198f](https://github.com/CyberDNS/nornwatt/commit/c44198fb572ca47fcd0d9ddbd4574278fae8e060)).



## 0.1.3-dev (2026-11-18)

Dev snapshot from `main` (commit [0348df9](https://github.com/CyberDNS/nornwatt/commit/0348df97fae475645223ac08867d5416e49cb37b)).



## 0.1.3-dev (2026-11-18)

Dev snapshot from `main` (commit [4fce97f](https://github.com/CyberDNS/nornwatt/commit/4fce97f4d587861dba5fe6fb608f74a3722a68fa)).



## 0.1.3-dev (2026-11-18)

Dev snapshot from `main` (commit [36b8277](https://github.com/CyberDNS/nornwatt/commit/36b8277738a11ac06f820c2cba170a9cdf580380)).



## 0.1.3-dev (2026-11-17)

Dev snapshot from `main` (commit [f0d3ca8](https://github.com/CyberDNS/nornwatt/commit/f0d3ca84e5af1e4344213b850920da3c95a8b3f0)).



## 0.1.3-dev (2026-11-17)

Dev snapshot from `main` (commit [e92ede0](https://github.com/CyberDNS/nornwatt/commit/e92ede07aae836d8f16fac1f3e99f6f1d525319b)).



## 0.1.3-dev (2026-11-17)

Dev snapshot from `main` (commit [e893919](https://github.com/CyberDNS/nornwatt/commit/e893919783a9f28c7d7964bc83644dbf486fa206)).



## 0.1.3-dev (2026-11-17)

Dev snapshot from `main` (commit [04e5f5e](https://github.com/CyberDNS/nornwatt/commit/04e5f5e87d0ff945ae24053dc7848e7c15cffd4f)).



## 0.1.3-dev (2026-11-17)

Dev snapshot from `main` (commit [8c57a24](https://github.com/CyberDNS/nornwatt/commit/8c57a2446efdb55f831f81f0e62d026e8c4da12c)).



## 0.1.3-dev (2026-11-17)

Dev snapshot from `main` (commit [f787192](https://github.com/CyberDNS/nornwatt/commit/f7871929732f2c64cd009d9490aa1699ebc2ac72)).



## 0.1.3-dev (2026-11-16)

Dev snapshot from `main` (commit [43d5e0a](https://github.com/CyberDNS/nornwatt/commit/43d5e0a19ba2a4209a7779373c5ef845ca6c9a83)).



## 0.1.3-dev (2026-11-16)

Dev snapshot from `main` (commit [b7862d9](https://github.com/CyberDNS/nornwatt/commit/b7862d9e980f883d3a340ec0ff8a2934454e3e45)).



## 0.1.3-dev (2026-11-16)

Dev snapshot from `main` (commit [c22f699](https://github.com/CyberDNS/nornwatt/commit/c22f699de94338de276121576bbd1455019135ed)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [167302b](https://github.com/CyberDNS/nornwatt/commit/167302bd9a852af3c18ace122841aa1bc4bb3673)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [a63a9c4](https://github.com/CyberDNS/nornwatt/commit/a63a9c4ec7676a691b175afa852ee801b5a0990b)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [af8b52c](https://github.com/CyberDNS/nornwatt/commit/af8b52ce8292eb7cbd774d4fa6a5328513e5f4ee)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [5ffebdb](https://github.com/CyberDNS/nornwatt/commit/5ffebdbec9445d12f8e0b03b92c74a58aa6359de)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [9d3ddfe](https://github.com/CyberDNS/nornwatt/commit/9d3ddfe94e80d6585c38eb69953d2d9a00c176ac)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [a08ac10](https://github.com/CyberDNS/nornwatt/commit/a08ac109268b7119dccecd32b7ab40875619b31f)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [d4c0742](https://github.com/CyberDNS/nornwatt/commit/d4c0742ab944ffd022ceab23a0e33aae30734950)).



## 0.1.3-dev (2026-11-15)

Dev snapshot from `main` (commit [e9689e4](https://github.com/CyberDNS/nornwatt/commit/e9689e4c9c67f0175c5e8916b4b41e3ce94cedae)).



## 0.1.3-dev (2026-11-14)

Dev snapshot from `main` (commit [858f35f](https://github.com/CyberDNS/nornwatt/commit/858f35f8a76f68ebb1ea626dfe0c9e51ad41350c)).



## 0.1.3-dev (2026-11-13)

Dev snapshot from `main` (commit [3d51f76](https://github.com/CyberDNS/nornwatt/commit/3d51f766615693b305e23f38e9aae2c948075a9e)).



## 0.1.3-dev (2026-11-01)

Dev snapshot from `main` (commit [3717b60](https://github.com/CyberDNS/nornwatt/commit/3717b609c6e4e74e6222aee039e935a17610f44a)).



## 0.1.2-dev (2026-11-01)

Dev snapshot from `main` (commit [f3a5e81](https://github.com/CyberDNS/nornwatt/commit/f3a5e810ef73f12f40fe449b3c34ef489ae9deba)).



## 0.1.0-dev (2026-10-12)

Dev snapshot from `main` (commit [103db11](https://github.com/CyberDNS/nornwatt/commit/103db11d8d10e19958b76ebfd0251ca2a723268d)).



## 0.1.0-dev (2026-10-12)

Dev snapshot from `main` (commit [0ef02f2](https://github.com/CyberDNS/nornwatt/commit/0ef02f2970f060c2eec3ebb69f5166b24629f5d8)).



## 0.1.0-dev (2026-09-29)

Dev snapshot from `main` (commit [eb45a44](https://github.com/CyberDNS/nornwatt/commit/eb45a4492fd182698fde48c96425c32299292cc3)).



## 0.1.0-dev (2026-09-27)

Dev snapshot from `main` (commit [e47f8a2](https://github.com/CyberDNS/nornwatt/commit/e47f8a21f76ae2fae75d867127425c6786a4dffb)).



## 0.1.0-dev (2026-09-26)

Dev snapshot from `main` (commit [708fe7d](https://github.com/CyberDNS/nornwatt/commit/708fe7d86f66e19a2b30c9f71b787f67a915c732)).



## 0.1.0-dev (2026-09-15)

Dev snapshot from `main` (commit [e1133be](https://github.com/CyberDNS/nornwatt/commit/e1133be11a61f5c83d6399c27a6c3e29d2b18227)).



## 0.1.0-dev (2026-09-14)

Dev snapshot from `main` (commit [20ca26b](https://github.com/CyberDNS/nornwatt/commit/20ca26b4429402b5ae676fbf46e373f6f974af17)).



## 0.1.0-dev (2026-09-13)

Dev snapshot from `main` (commit [f26f0a9](https://github.com/CyberDNS/nornwatt/commit/f26f0a951a2e38d160c43ce14842db29a105d6f6)).



## 0.1.0-dev (2026-08-09)

Dev snapshot from `main` (commit [001e25e](https://github.com/CyberDNS/nornwatt/commit/001e25e1bc21f7dfd4cf9effac7766326f6c8adf)).



## 0.1.0-dev (2026-08-09)

Dev snapshot from `main` (commit [4f42604](https://github.com/CyberDNS/nornwatt/commit/4f4260427397f0092bc4e3ac4ef881f4efd2d9a9)).



## 0.1.0-dev (2026-08-09)

Dev snapshot from `main` (commit [3037c59](https://github.com/CyberDNS/nornwatt/commit/3037c5924d4d28120d41ca835fc1ce9f160ef39b)).



## 0.1.0-dev (2026-07-12)

Dev snapshot from `main` (commit [1cbe31e](https://github.com/CyberDNS/nornwatt/commit/1cbe31e2f53149de2c64ce18f9b2d132552c78cd)).



## 0.1.0-dev (2026-07-12)

Dev snapshot from `main` (commit [2ac18b5](https://github.com/CyberDNS/nornwatt/commit/2ac18b5b74772636b2c7bfcccd8df57cb3d47485)).



## 0.1.0-dev (2026-07-11)

Dev snapshot from `main` (commit [421f702](https://github.com/CyberDNS/nornwatt/commit/421f702893637e7a76fb1e4df6de98ab1ccce433)).



## 0.1.0-dev (2026-07-10)

Dev snapshot from `main` (commit [826eceb](https://github.com/CyberDNS/nornwatt/commit/826eceb813421496fcb5dd4856d21a1748617259)).



## 0.1.0-dev (2026-07-05)

Dev snapshot from `main` (commit [0b3d686](https://github.com/CyberDNS/nornwatt/commit/0b3d686d63481a2c594a5c606315050d99fb6093)).



## 0.1.0-dev (2026-07-05)

Dev snapshot from `main` (commit [a6755c9](https://github.com/CyberDNS/nornwatt/commit/a6755c909a1b28dd12d4cc3368f4b2bf7304c92a)).



## 0.1.0-dev (2026-07-05)

Dev snapshot from `main` (commit [481da0d](https://github.com/CyberDNS/nornwatt/commit/481da0d7bcc2ad07d257803ee49c4a5c18cd11d5)).



## 0.1.0-dev (2026-07-05)

Dev snapshot from `main` (commit [b09f5df](https://github.com/CyberDNS/nornwatt/commit/b09f5df34c2c447376e65d756a27aa462123edd3)).



## 0.1.0-dev (2026-07-05)

Dev snapshot from `main` (commit [9f439d3](https://github.com/CyberDNS/nornwatt/commit/9f439d348c757553b61cbd5d68c999c0b0fcf1a8)).



## 0.1.0-dev (2026-07-05)

Dev snapshot from `main` (commit [08ffa29](https://github.com/CyberDNS/nornwatt/commit/08ffa29c7b46b276f613a329cea4e44f972d25a5)).



## 0.1.0-dev (2026-06-24)

Dev snapshot from `main` (commit [0cf041a](https://github.com/CyberDNS/nornwatt/commit/0cf041a3eabe0e591f581b2b861a0015a00dd27b)).



## 0.1.0-dev (2026-06-24)

Dev snapshot from `main` (commit [ae009bc](https://github.com/CyberDNS/nornwatt/commit/ae009bcdc392cfb25ca280bf613eb925a2148b8a)).



## 0.1.0-dev (2026-04-18)

Dev snapshot from `main` (commit [b1172d5](https://github.com/CyberDNS/nornwatt/commit/b1172d57f0b327a2fcfde3e0f7ac001951777b63)).



## 0.1.0-dev (2026-04-18)

Dev snapshot from `main` (commit [704955e](https://github.com/CyberDNS/nornwatt/commit/704955ed4e2d6f413d04bf36efd44c18b977e47f)).



## 0.1.0-dev (2026-04-05)

Dev snapshot from `main` (commit [b4b3cf7](https://github.com/CyberDNS/nornwatt/commit/b4b3cf7d13b6f781d0d56d49e126e5a78cb987cb)).



## 0.1.0-dev (2026-03-30)

Dev snapshot from `main` (commit [cd98259](https://github.com/CyberDNS/nornwatt/commit/cd98259afa70a039d6bc2924eaa757ed55e8e380)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [914ecf6](https://github.com/CyberDNS/nornwatt/commit/914ecf65224221e625f3707b7bd1331bf06e5e21)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [d4e00fd](https://github.com/CyberDNS/nornwatt/commit/d4e00fd5a7fdf23a76cf649af4f794be6b52919a)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [03d0a6b](https://github.com/CyberDNS/nornwatt/commit/03d0a6bff47130b100c70b0f23d02f10b8081c06)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [348f5b5](https://github.com/CyberDNS/nornwatt/commit/348f5b592a9362168f6a418a16e3ba56ac31fd41)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [81581b6](https://github.com/CyberDNS/nornwatt/commit/81581b6e2dae3605efc18604c92e2729c21fc285)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [9fe2385](https://github.com/CyberDNS/nornwatt/commit/9fe2385bd238abf37dcbe132a3d5c6d870676b01)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [6579029](https://github.com/CyberDNS/nornwatt/commit/657902984630921fc06eff390931cbf50417add8)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [99312ff](https://github.com/CyberDNS/nornwatt/commit/99312ff467ede91d0736a9fca483d0f58585df50)).



## 0.1.0-dev (2026-03-29)

Dev snapshot from `main` (commit [01bb007](https://github.com/CyberDNS/nornwatt/commit/01bb007a8e08c889383d7302ddf97739d760b937)).



This add-on tracks the `dev` tag of [ghcr.io/cyberdns/nornwatt](https://github.com/CyberDNS/nornwatt).
For detailed release notes see the [upstream releases](https://github.com/CyberDNS/nornwatt/releases).

## 0.0.1
- Initial release of the Nornwatt (dev) Home Assistant add-on.