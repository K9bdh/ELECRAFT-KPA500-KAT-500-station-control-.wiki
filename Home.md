# Station Web — Elecraft KPA500 & KAT500 Web Control

Control and watch an Elecraft **KPA500** amplifier and **KAT500** tuner from any web browser (PC, Mac, iPhone or iPad), together with the station's **TP-Link Kasa** power switches, on one password-protected page.

Station Web is a small Python program with **no third-party packages**. It connects to the **KPA500 Remote** and **KAT500 Remote** server programs that already run at your station and serves their controls as a web page. Nothing at the station needs changing.

```
browser ──HTTPS/VPN──> Station Web ──> KPA500 Remote server :4626 ──> amplifier
                                   ├─> KAT500 Remote server :4627 ──> tuner
                                   └─> Kasa smart plugs :9999 ──> mains power
```

## Start here

| I want to… | Page |
|---|---|
| Install and run it | [[Installation]] |
| Learn the main page and taking control | [[Using the Page]] |
| Set up smart-plug power switches | [[Power Switches]] |
| Manage connections and accounts | [[Admin Page]] |
| Use it from my phone or away from home | [[Remote Access]] |
| Edit `station-web.json` | [[Configuration]] |
| Understand how it is protected | [[Security]] |
| Show the KPA500/KAT500 in SmartSDR | [[FLEX Bridge]] |
| Fix a problem | [[Troubleshooting]] |
| Run the tests or contribute | [[Development]] |

## Safety first

- **Operate, Power Off, Tune** and reconnecting the amplifier's key line always ask first, and the server refuses them without that confirmation.
- **Tune never transmits from the web page.** You key the radio yourself.
- Controls show only what the station last reported. A lost link reads **STATE UNKNOWN**, never a guess.
- Nothing switches by itself — not on start-up, reconnect or a timer.

## Project status

| Part | Tested how |
|---|---|
| KPA500 and KAT500 protocol and display rules | Automated tests; used with a real KPA500 and KAT500 |
| Website, sign-in, control rules | Automated tests, including simulated KPA500 and KAT500 servers |
| Kasa power switches | Automated tests with simulated plugs; used with real HS103 and EP10 plugs |
| Whole program | In daily use at the author's station on Windows 11 |
| FLEX bridge | Experimental; tested with one FLEX-6600 (firmware 4.2.20) |

Current version: **0.4.0+power**. It has been used at one station so far — please [open an issue](https://github.com/K9bdh/ELECRAFT-KPA500-KAT-500-station-control-/issues) to report what works and what doesn't on your equipment.

---

Elecraft, KPA500 and KAT500 are trademarks of Elecraft, Inc. This project is not affiliated with or endorsed by Elecraft. It is clean-room: written from public documentation and observed network traffic, without inspecting any Elecraft program. Licensed under MIT.
