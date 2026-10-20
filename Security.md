# Security

## Accounts and sign-in

- **Passwords** are stored as **scrypt** hashes in `users.json`.
- **Sign-ins** are random tokens kept in memory, so restarting Station Web signs everyone out. They expire after **12 hours idle** or **7 days**.
- The **first admin** can only be created on the computer running the website, never through the website.

## Browser protections

- Cookies are `HttpOnly` and `SameSite=Strict`, plus `Secure` with HTTPS.
- Every change needs the session's **CSRF token**, and cross-site requests are refused.
- A strict **Content-Security-Policy**, no framing and no caching.
- Limits on request size, headers, time and open pages.

## Lockout

- Five wrong passwords from one address lock it out for **1 minute**, doubling with each further failure up to **an hour**.
- There is also a limit across all addresses.

## Station safety

- Consequential actions (**Operate**, **Power Off**, **Tune**, reconnecting the key line) need an explicit confirmation, and the **server** enforces it — not just the page.
- **Tune never transmits** from the web page.
- Only one person has control at a time.
- Power switches never change on their own; **Protected** switches can't be turned off from the website.
- A lost link shows **STATE UNKNOWN**, never a guess.

## Secrets

- `station-web.json` can hold Elecraft server passwords. Prefer `password_env` or (on Mac) `password_keychain`. See [[Configuration]].
- On Mac and Linux the file must be `chmod 600`, or Station Web refuses to start.
- Saved passwords are never shown on the [[Admin Page]].

## Known limitation

The **Elecraft Remote protocol sends its password unencrypted** between Station Web and the KPA500/KAT500 Remote servers. Run Station Web next to the servers, or over a VPN.

## Exposing the website

See [[Remote Access]]. The recommended setup is Tailscale with `behind_https_proxy`. Do not expose the page to the internet without HTTPS and long unique passwords.
