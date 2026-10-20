# Power Switches

Station Web can show and switch **TP-Link Kasa** smart plugs that use the older local protocol (port 9999): single-outlet plugs such as the **HS103, EP10 and KP125**. Power strips and Tapo plugs are not supported. The Kasa phone app keeps working alongside.

## State

Each switch shows **ON**, **OFF** or **STATE UNKNOWN**, as the plug last reported it. A plug reads unknown when:

- it has not answered for **10 seconds**, or
- a different device answers at its address.

## Who can switch

- **On** and **Off** work only for the person in control, and only on switches an admin has set to **Control**.
- **View only** switches just show their state.
- A **Control** switch can be limited to chosen website accounts (**Who may switch**).

## Safety settings

| Setting | Effect |
|---|---|
| **Ask before Off** | Turning the switch off asks first. |
| **Protected** | The switch can't be turned off from the website at all. Use this for the outlet that powers the computer running Station Web. |

- **Nothing switches by itself:** not when the website starts, reconnects, or on a timer.
- **Address check:** just before switching, the website checks that the same plug (by MAC address) still answers at that address.

## Adding switches

On the [[Admin Page]] → **Power Switches**:

1. **Find Switches** searches your network for Kasa plugs. Press **Add** next to one, or use **Add by IP Address**.
2. New switches start **View only**.
3. For each switch set the name, **Access**, **Who may switch**, **Ask before Off** and **Protected**, then press **Save**. **↑** and **↓** set the order on the page.

None of this switches a plug.

> **Give each plug a fixed address** with a DHCP reservation in your router, so the address check keeps passing.

## Configuration

In `station-web.json`, the `power` object holds `poll_s` (seconds between readings, default 3) and a `switches` list. See [[Configuration]].
