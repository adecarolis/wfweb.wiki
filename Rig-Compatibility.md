# Rig compatibility

wfweb ships a rig file for each model below, inherited from wfview and extended as people report. "Reported" means someone has run it and said so in an issue or discussion; blank means nobody has told us yet. **If your rig works, or does not, edit this page** (or post in [Discussions](https://github.com/adecarolis/wfweb/discussions) and someone will). A model missing from the list falls back to a generic profile that covers frequency, mode and basic control.

Column meanings: **Server USB / LAN** is the Server build over that connection; **Standalone** is the browser-only build (Icom over USB only); **Scope** is whether the waterfall works; **CI-V max** is the fastest rate the radio's port takes (wfweb's rig file knows it and auto-detects).

## Icom transceivers

| Rig | Server USB | Server LAN | Standalone | Scope | CI-V max | Notes |
|---|:---:|:---:|:---:|:---:|---|---|
| IC-705 | reported | reported (Wi-Fi) | reported | ✓ | 115200 | The reference portable. TX audio and span fixed in 0.8.x ([#78](https://github.com/adecarolis/wfweb/issues/78), [#79](https://github.com/adecarolis/wfweb/issues/79)). RADE / FreeDV transmit over Wi-Fi needs a version after 0.9.5 ([#158](https://github.com/adecarolis/wfweb/issues/158)). |
| IC-7300 | **bench rig** | — (no LAN) | reported | ✓ | 115200 | The reference rig; most testing happens here. See [Icom Menu Settings](Icom-Menu-Settings) for the CI-V USB menu. |
| IC-7300 Mk2 | reported | reported | | ✓ | 115200 | Memory write fixed in 0.9.1 ([#111](https://github.com/adecarolis/wfweb/issues/111)). |
| IC-7610 | reported | reported | | ✓ | 115200 | ANT 1/2 and RX ANT ([#76](https://github.com/adecarolis/wfweb/issues/76)). Web mic over LAN needs DATA OFF MOD = LAN ([#72](https://github.com/adecarolis/wfweb/issues/72)). |
| IC-9700 | | reported | | ✓ | 115200 | RADE / FreeDV keyed with no power over LAN up to 0.9.5; fixed after it, not yet confirmed on this rig ([#158](https://github.com/adecarolis/wfweb/issues/158)). |
| IC-7100 | | — | | ✓ | 19200 | |
| IC-7600 | reported | — | | ✓ | 19200 | Several fixes in 0.8.x ([#97](https://github.com/adecarolis/wfweb/issues/97), [#99](https://github.com/adecarolis/wfweb/issues/99), [#108](https://github.com/adecarolis/wfweb/issues/108)). Power-on only via [REMOTE]; USB goes dead in standby ([#104](https://github.com/adecarolis/wfweb/issues/104)). |
| IC-7200 | | — | | — | 19200 | No scope on the radio. |
| IC-718 | reported | — | | — | 19200 | No scope, no radio memories: wfweb keeps its own memory list ([#114](https://github.com/adecarolis/wfweb/issues/114)). |
| IC-7000 | reported (Digirig, macOS) | — | | — | 19200 | Generic profile; reported working on Apple Silicon ([#3](https://github.com/adecarolis/wfweb/issues/3)). |
| IC-7410 | | — | | — | | Listed as auto-detected over USB; no report yet. |
| IC-7760 | | | | ✓ | 115200 | Rig file present; no report yet. |
| IC-785x | | | | ✓ | 115200 | Rig file present; no report yet. |
| IC-905 | | | | ✓ | 115200 | Rig file present; no report yet. |
| IC-9100 | | — | | — | 19200 | Rig file present; no report yet. |
| IC-706 / 706MkII / 706MkIIG | | — | | — | 19200 | Rig file present; no report yet. |
| IC-746 / 746PRO | | — | | — | 19200 | Memory channels not supported (no published memory layout). |
| IC-756 / PRO / PROII / PROIII | | — | | — | 19200 | Memory channels not supported on the PRO (no published layout). |
| ID-31 | | — | | — | 38400 | Rig file present; no report yet. |

## Icom receivers

| Rig | Server USB | Server LAN | Standalone | Scope | CI-V max | Notes |
|---|:---:|:---:|:---:|:---:|---|---|
| IC-R8600 | | | | ✓ | 115200 | Rig file present; no report yet. |
| IC-R8500 | | — | | — | 19200 | Rig file present; no report yet. |
| IC-R7100 | | — | | — | 19200 | Rig file present; no report yet. |

## Kenwood and Yaesu (Server build only)

The Standalone build speaks only CI-V. On the Server these rigs use their own CAT dialects through wfview's commanders. Expect frequency, mode and basic control; the mode panels (FT8, JS8, CW, RTTY, SSTV, packet) work wherever audio reaches the browser. Band keys do a native band-select rather than recalling a band-stacking register.

| Rig | Server USB | Server LAN | Scope | Notes |
|---|:---:|:---:|:---:|---|
| Kenwood TS-590SG | | — | — | Rig file present; no report yet. |
| Kenwood TS-890S | | | ✓ | Rig file present; no report yet. |
| Yaesu FT-710 | | — | | Rig file present; no report yet. |
| Yaesu FTX-1 | | — | | Rig file present; no report yet. |

## Interfaces

| Interface | Status | Notes |
|---|---|---|
| Radio's own USB (CI-V + audio codec) | the normal path | One cable; see [Icom Menu Settings](Icom-Menu-Settings). |
| Digirig | reported | IC-7000 on macOS ([#3](https://github.com/adecarolis/wfweb/issues/3)). Audio arrives as the Digirig's codec: pass `--audio-device` if it is not picked by default. |
| CI-V adapter on [REMOTE] (CT-17 style) | control only | Too slow for scope data; no audio. |
| Icom RS-BA1 / LAN accessories | as LAN rig | Same as the radio's built-in Ethernet. |

## How to add a row

Say which build, which connection, the OS the server runs on (if any), and what did and did not work: scope, RX audio, TX audio from the browser mic, power on/off, memories, and any mode panel you tried. A link to the issue or discussion where you described it is the most useful part.
