# Configuration (`station-web.json`)

The first-run setup writes this file. The [[Admin Page]] edits most settings; the `web` object is edited by hand and **needs a restart** afterwards.

**Where it lives**

| System | Location |
|---|---|
| Windows | The program folder (next to `Station Web.bat`) |
| Mac | `~/Library/Application Support/Station Web/` |

## Settings

| Object | Settings |
|---|---|
| `web` | `station_name`, `listen_host`, `listen_port`, `public_view`, `behind_https_proxy`, `trusted_proxies`, `tls_cert`, `tls_key`, `users_file`, `log_file` |
| `kpa500`, `kat500` | `host`, `port`, `username`, and **one of** `password`, `password_env` (an environment variable) or `password_keychain` (a macOS Keychain entry); `enabled`, `auto_connect` |
| `power` | `poll_s` (seconds between readings, default 3) and `switches`: each with `name`, `host`, `mac`, `access` (`"view"` or `"control"`), `confirm_off`, `protected`, and optional `users` |

## Example

This is `station-web.example.json` from the repository:

```json
{
  "web": {
    "listen_host": "127.0.0.1",
    "listen_port": 8450,
    "users_file": "users.json",
    "log_file": "station-web.log",
    "behind_https_proxy": false
  },
  "kpa500": {
    "host": "station.example.net",
    "port": 4626,
    "username": "admin",
    "password_env": "KPA500_PASSWORD"
  },
  "kat500": {
    "host": "station.example.net",
    "port": 4627,
    "username": "admin",
    "password_env": "KAT500_PASSWORD"
  },
  "power": {
    "poll_s": 3,
    "switches": [
      {
        "name": "Radio cooling fan",
        "host": "192.168.1.50",
        "mac": "00:00:5E:00:53:01",
        "access": "control",
        "confirm_off": false,
        "protected": false
      }
    ]
  }
}
```

## Keeping passwords out of the file

Instead of `password`, use:

- `password_env` — the name of an environment variable that holds the password; or
- `password_keychain` — a macOS Keychain entry (Mac only).

## File permissions

On a Mac or Linux, a file containing passwords must be readable by you only, or Station Web refuses to start:

```sh
chmod 600 station-web.json
```

On Windows, keep the program folder private.

## Common changes

| Goal | Setting |
|---|---|
| Require sign-in even to watch | `"public_view": false` |
| Serve via Tailscale or another HTTPS proxy | `"behind_https_proxy": true` (plus `trusted_proxies` for a reverse proxy) |
| Listen on the home network | `"listen_host": "0.0.0.0"` |
| Change the port | `"listen_port": 8450` |
| Serve HTTPS directly | `tls_cert` and `tls_key` |
