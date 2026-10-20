# FLEX Bridge (experimental)

For Windows stations with a **FlexRadio FLEX-6000**. Tested with one **FLEX-6600 (firmware 4.2.20)** only — please report results with other models and firmware.

There are three tools, each with a `.bat` launcher:

| Launcher | What it does |
|---|---|
| **Flex KPA500 Bridge.bat** | Shows the KPA500 in SmartSDR with meters, status and an OPR button. Optional transmit interlock. |
| **Flex KAT500 Bridge.bat** | Shows the KAT500 to the radio as a tuner; optionally lets SmartSDR's tuner buttons work it. |
| **Flex Probe.bat** | Read-only: records what your radio reports. Changes nothing. |

Each bridge **asks whether you are at the station and watching** before it starts (`--operator-present` is required), and **changes nothing unless you opt in**. Passwords are typed hidden and are not saved.

## KPA500 bridge

The launcher asks:

1. Are you at the station? (type `YES`)
2. Radio IP address (Enter searches the network).
3. Let SmartSDR's **OPR** button switch the KPA500 between STANDBY and OPERATE? → `--allow-operate`, then the KPA500 server username and password.
4. **Transmit interlock:** hold transmit on ANT1 unless the KPA500 is ready? → `--interlock`.
5. With the interlock, the **maximum drive** in OPERATE, 1–40 W (default 30) → `--max-drive`.

The interlock lets the radio transmit on the amplifier's antenna only when the KPA500 is confirmed in **STANDBY**, or in **OPERATE with drive at or below the maximum**.

Without `--allow-operate`, the KPA500 is only watched.

Options (`py -3 -m station_web.flex.bridge --help`):

| Option | Purpose |
|---|---|
| `--operator-present` | Required: you are at the station and watching |
| `--radio`, `--radio-port` | Radio address (default: find it on the network) |
| `--kpa-host`, `--kpa-port`, `--kpa-user` | KPA500 Remote server (user needed with `--allow-operate`) |
| `--allow-operate` | Let SmartSDR's OPR switch STANDBY/OPERATE |
| `--interlock`, `--max-drive` | Transmit interlock and its drive limit (1–40 W, default 30) |
| `--ant` | Radio antenna port of the amplifier |
| `--minutes` | Stop after N minutes (0 = until Ctrl+C) |
| `--serial`, `--model`, `--listen-port`, `--udp-port` | How the amplifier is presented to the radio |
| `--plain-status`, `--meter-header`, `--meter-stream`, `--observer` | Troubleshooting only |

## KAT500 bridge

The launcher asks:

1. Are you at the station? (type `YES`)
2. Radio IP address (Enter searches the network).
3. Let SmartSDR's tuner buttons work the KAT500? → `--allow-control`, then the KAT500 server username and password. The mapping is:
   - **Operate** = Auto
   - **Standby** = Bypass
   - **Bypass on/off** = Bypass / Auto
   - **Tune** = arms a KAT500 tune
4. Should **Tune** also key the radio's tune carrier? → `--auto-key`. The bridge then keys it itself (Tune Power 10–29 W, at most 10 s). Otherwise **you** key it.

Options (`py -3 -m station_web.flex.tuner_bridge --help`):

| Option | Purpose |
|---|---|
| `--operator-present` | Required |
| `--radio`, `--radio-port` | Radio address |
| `--kat-host`, `--kat-port`, `--kat-user` | KAT500 Remote server |
| `--allow-control` | Let SmartSDR's tuner buttons work the KAT500 |
| `--auto-key` | With `--allow-control`: Tune also keys the tune carrier |
| `--ant` | Antenna port(s) the tuner is on, e.g. `ANT1` or `ANT1,ANT2` (default ANT1) |
| `--serial`, `--listen-port`, `--minutes` | Presentation and run time |

Extra options go after the file name, e.g. `"Flex KAT500 Bridge.bat" --ant ANT1,ANT2`.

## Probe

`Flex Probe.bat` (or `py -3 -m station_web.flex.probe [--radio IP] [--seconds N]`) sends the radio only status requests and records the replies. Use it to see what your radio reports before enabling a bridge.

## Logs

Each tool writes a log to the `flex-logs` folder and prints its path when it stops. Attach it, with a screenshot of what SmartSDR showed, when [reporting an issue](https://github.com/K9bdh/ELECRAFT-KPA500-KAT-500-station-control-/issues).

## Starting with the station

**Start Station.bat** (and the desktop icon from **Create Desktop Shortcut.bat**) starts Station Web and both bridges. The bridges open in normal windows because each asks its questions first.
