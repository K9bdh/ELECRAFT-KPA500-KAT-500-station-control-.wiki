# Using the Page

## Panels

### Amplifier (KPA500)
- Meters for power, SWR, temperature, current and voltage.
- Status and faults.
- **Standby** / **Operate**, **Power**, band, fan, attenuator, **Clear Fault** and the fault speaker.
- Reconnecting the key line when the amplifier has interrupted it.

### Tuner (KAT500)
- SWR (with and without bypass), and forward and reflected readings.
- Mode, antenna, **Bypass Relay**, **Tune** and **Power**.

### Power
- Turn Kasa smart plugs on and off, with per-switch safety settings. See [[Power Switches]].

## Watching vs. control

- **Watching needs no sign-in.** Anyone who can open the page sees the meters and status. Viewers who are not signed in never see your server addresses.
- To require a sign-in even to watch, set `"public_view": false` in the `web` section (see [[Configuration]]).
- **Take Control…** asks for your website username and password every time. Signing in *is* taking control: **only one browser has control at a time.**

### When control ends

You go back to view-only when:

- you press **Release Control**;
- someone else takes control;
- your page has been closed for **30 seconds**;
- **12 hours** pass without activity.

## Actions that ask first

**Operate**, **Power Off**, **Tune** and reconnecting the amplifier's key line always ask for confirmation, and the server refuses them without it.

**Tune never transmits.** It prepares the KAT500; you key the radio yourself.

## What the display means

- Controls **snap back** until the station confirms a change. The amplifier and tuner are the truth — the page only shows what they report.
- If the link to a server is lost, its controls read **STATE UNKNOWN**.
- If the website itself is lost, everything reads unknown.

## High-SWR alarm

The high-SWR alarm (**2.5 : 1**) sounds in browsers with the sound box ticked. Browsers allow sound only after you have clicked something on the page.

## Logs

`station-web.log` records page openings and closings, link changes, and every command and status line.
