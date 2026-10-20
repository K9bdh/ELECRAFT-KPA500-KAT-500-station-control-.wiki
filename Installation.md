# Installation

## What you need

- **Python 3.11 or newer** from [python.org](https://www.python.org/downloads/). No other packages are needed.
- The Elecraft **KPA500 Remote** and/or **KAT500 Remote** server programs running at the station, connected to the amplifier and tuner. Note each server's:
  - address,
  - port (**4626** for KPA500 and **4627** for KAT500 by default),
  - username and password.
- Optional: **TP-Link Kasa** smart plugs that use the older local protocol — single-outlet plugs such as the **HS103, EP10 and KP125**. Power strips and Tapo plugs are not supported.

## Download

1. On the [repository page](https://github.com/K9bdh/ELECRAFT-KPA500-KAT-500-station-control-) click **Code → Download ZIP** and unzip it, or use `git clone`.
2. Put the folder somewhere permanent, for example `Documents\Station Web`.

## Windows

1. Double-click **Station Web.bat**.
2. The first time, it asks for:
   - a **station name** to show on the page, for example "K9XYZ Station";
   - the **KPA500 and KAT500 server** addresses, usernames and passwords (press Enter to skip one and add it later on the [[Admin Page]]);
   - a **website username and password** (10 or more characters). This is your sign-in to this website, *not* the Elecraft password.
3. Your browser opens `http://127.0.0.1:8450/`. Keep the window open; closing it stops the website.

Settings are kept in `station-web.json` and `users.json` in the program folder. `station-web.json` holds the Elecraft server passwords you entered, so **keep the folder private**.

### Desktop icon

Double-click **Create Desktop Shortcut.bat** once. The icon is named after your station name and runs **Start Station.bat**, which:

- starts the website minimized (or opens the page if it is already running);
- starts the two FLEX bridges (each asks its own questions first — see [[FLEX Bridge]]).

A program that is already running is not started twice. If you move the folder, run **Create Desktop Shortcut.bat** again.

## Mac

1. Double-click **Station Web.command**. If macOS blocks it, right-click it and choose **Open**.
2. The first time, it asks for a station name, the server details and a website username and password, as on Windows.
3. Your browser opens `http://127.0.0.1:8450/`. Keep the Terminal window open.

The launcher looks for Python 3.11+ in the python.org framework install, Homebrew (`/opt/homebrew`, `/usr/local`) and `/usr/bin`.

Settings live in `~/Library/Application Support/Station Web/`.

## Website accounts from the command line

```sh
python3 -m station_web set-password NAME --admin   # add an admin, or change a password
python3 -m station_web set-password NAME           # add an operator
python3 -m station_web list-users
python3 -m station_web remove-user NAME
```

On Windows use `py -3` in place of `python3`. Run these in the program folder, or add `--config <path to station-web.json>`.

> The **first admin account can only be made on the computer running the website**, never through the website, so nobody can claim a new installation from the network.

## Next steps

- [[Using the Page]]
- [[Remote Access]] to use it from a phone or laptop
