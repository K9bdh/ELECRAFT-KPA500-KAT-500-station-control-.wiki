# Remote Access

By default Station Web only answers on the computer it runs on (`127.0.0.1:8450`).

## Recommended: Tailscale

[Tailscale](https://tailscale.com) is a free VPN.

1. Install it on the station computer and on your phone or laptop.
2. Publish the page with Tailscale's `serve` feature, for example `tailscale serve --bg 8450`. Check Tailscale's current documentation for the exact command.
3. Set `"behind_https_proxy": true` in the `web` section of `station-web.json`, and restart.

Only your own devices can open the page, and it is served over HTTPS.

## Home network only

Set `"listen_host": "0.0.0.0"` and open `http://<computer's address>:8450/` from another device.

> Passwords then cross your home network **unencrypted**.

## Open to the internet

**Don't**, unless:

- it is behind HTTPS — either `tls_cert` / `tls_key`, or a reverse proxy with `behind_https_proxy` and `trusted_proxies`; and
- every account has a long, unique password.

Read [[Security]] first.

## The Elecraft link

The Elecraft Remote protocol sends its password **unencrypted** between Station Web and the KPA500/KAT500 Remote servers. Run Station Web on the same computer or network as the servers, or connect to them over a VPN.
