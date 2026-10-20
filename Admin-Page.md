# Admin Page

Open `/admin` (the **Admin** link at the bottom of the main page) and sign in with an **admin** account. Using the Admin page **never takes control** of the station.

## Station Connections

- Each Elecraft server's address, port, username and password, and whether it connects automatically.
- **Save and Reconnect** sends only the login, never a command to the amplifier or tuner.
- Saved passwords are never shown; leave the box blank to keep the current one.

## Power Switches

- **Find Switches**, **Add**, **Add by IP Address**.
- Per switch: name, **Access**, **Who may switch**, **Ask before Off**, **Protected**, then **Save**; **↑** / **↓** to reorder.
- Details on [[Power Switches]].

## Website Accounts

- Add accounts, change passwords, change roles, remove accounts.
- **Operators** can take control of the station.
- **Admins** can also use the Admin page.

The very first admin must be created on the station computer — see [[Installation#website-accounts-from-the-command-line]].

## Website → Station name

The name at the top of the page and in the browser tab. It takes effect at once.

## What is not on the Admin page

The `web` section of `station-web.json` (listen address, port, HTTPS options, `public_view`, etc.) is edited by hand and needs a restart. See [[Configuration]].
