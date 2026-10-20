# Troubleshooting

## Starting up

| Symptom | What to do |
|---|---|
| "Python 3.11 or newer was not found" | Install Python 3.11+ from [python.org](https://www.python.org/downloads/). On Windows, the `py` launcher is used if present. |
| Mac: **Station Web.command** is blocked | Right-click it and choose **Open**. |
| Mac/Linux: Station Web refuses to start, mentioning file permissions | The config holds passwords and must be readable by you only: `chmod 600 station-web.json`. See [[Configuration]]. |
| Setup questions appear every time | Setup runs when `station-web.json` or `users.json` is missing. Check you're starting it from the same folder (Windows) or that `~/Library/Application Support/Station Web/` holds both files (Mac). |
| Closing the window stopped the page | That's expected. Keep the window open, or use **Start Station.bat** / the desktop icon, which starts it minimized. |
| Desktop icon does nothing after moving the folder | Run **Create Desktop Shortcut.bat** again from the new folder. |

## The page

| Symptom | What to do |
|---|---|
| A panel shows **STATE UNKNOWN** | Station Web has lost its link to that KPA500/KAT500 Remote server. Check the server program is running and reachable, and the address, port and credentials on the [[Admin Page]] → **Station Connections**. |
| Everything reads unknown | The browser has lost the website. Check the Station Web window is still running. |
| A control snaps back | Normal until the station confirms the change. If it never sticks, check `station-web.log` for the command and the device's reply. |
| Can't take control | **Take Control…** needs a website account (not the Elecraft password). Check the account on the [[Admin Page]]. After five wrong passwords an address is locked out for a minute, doubling up to an hour. |
| Lost control unexpectedly | Someone else took control, the page was closed for 30 s, or 12 hours passed without activity. See [[Using the Page]]. |
| Everyone signed out | Sign-ins are kept in memory; restarting Station Web signs everyone out. |
| SWR alarm makes no sound | Tick the sound box and click anything on the page first — browsers block sound until then. |
| Can't open the page from my phone | By default it only answers on the station computer. See [[Remote Access]]. |
| Server addresses aren't visible | Viewers who are not signed in never see them. |

## Power switches

| Symptom | What to do |
|---|---|
| Plug not found | Only older-protocol single-outlet Kasa plugs (HS103, EP10, KP125) are supported; power strips and Tapo plugs are not. Try **Add by IP Address**. |
| Plug reads **STATE UNKNOWN** | It hasn't answered for 10 s, or a different device (different MAC) answered at its address. Give each plug a DHCP reservation. |
| **On**/**Off** are unavailable | You must be in control, the switch must be set to **Control**, and if it is limited, your account must be allowed. **Protected** switches can never be turned off from the website. |

## FLEX bridge

- Run **Flex Probe.bat** first to see what the radio reports.
- Each tool saves a log in `flex-logs`. Include it, plus what SmartSDR showed and which buttons you pressed, in an issue.
- Troubleshooting options for the KPA500 bridge: `--plain-status`, `--meter-header`, `--meter-stream`, `--observer`. See [[FLEX Bridge]].

## Reporting a problem

[Open an issue](https://github.com/K9bdh/ELECRAFT-KPA500-KAT-500-station-control-/issues) with:

- operating system version and architecture;
- Station Web version (shown by `python3 -m station_web --help`);
- amplifier, tuner and radio models and firmware;
- how you connect (local, home network, Tailscale);
- the relevant part of `station-web.log` (remove passwords and addresses you don't want public).
