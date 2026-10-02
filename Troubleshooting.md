# Troubleshooting

This page covers the most common problems and their solutions. If your issue is not listed here, please [open a GitHub issue](https://github.com/firstof9/openevse/issues/new/choose).

---

## Setup & Discovery

### The integration is not discovered automatically

- Ensure your charger is on the **same network/VLAN** as Home Assistant. Zeroconf/mDNS discovery does not work across VLANs without an mDNS repeater.
- Try adding the integration manually via **Settings → Devices & Services → + Add Integration → OpenEVSE** and entering the charger's IP address directly.
- Confirm the charger is powered on and its WiFi LED is stable (not flashing).

### "Unable to connect to device" error during setup

- Verify the **IP address or hostname** is correct. Try opening `http://openevse.local` (or the IP) in a browser.
- If the charger has HTTP authentication enabled, make sure you've entered the correct **username and password**.
- Check if the charger is reachable via `ping openevse.local` from the Home Assistant host.
- If using **HTTPS**, ensure your SSL certificate is installed on the charger first.

### Integration set up but no entities appear

- Check that the integration shows a device in **Settings → Devices & Services → OpenEVSE**.
- Check Home Assistant logs for errors: **Settings → System → Logs**, filter by `openevse`.

---

## Entities & Sensors

### Some entities show as "Unavailable"

Entities with a firmware version requirement will show as **Unavailable** (not just hidden) if the charger firmware is too old. Check the **Controller Firmware** sensor to see your current version and compare it against the [firmware requirements table](Firmware-Updates#firmware-version-requirements).

### Sensor shows "Unknown" or "None"

- Certain sensors (e.g., solar/shaper diagnostics) only have values when the relevant feature is active.
- The charger may not have reported a value yet — wait for the next coordinator poll or trigger a manual refresh.
- Check Home Assistant logs for `Non-numeric state` warnings which may indicate a configuration mismatch.

### The Update entity is not finding new firmware

- The GitHub API may be rate-limiting requests (60/hour unauthenticated). Add a [GitHub Personal Access Token](Firmware-Updates#github-api-rate-limiting) to increase the limit to 5,000/hour.
- Trigger a manual check with `homeassistant.update_entity`.

---

## Services

### Service call returns an error about firmware version

Services such as `set_rfid_user`, `delete_rfid_user`, and `get_rfid_users` require specific firmware versions. The service will log a warning if the firmware version check fails. Upgrade the charger firmware to the required version.

### `set_limit` with type `soc` or `range` does nothing

These limit types require a **Vehicle SoC sensor** or **Vehicle Range sensor** to be configured in the integration options. The charger needs to receive current vehicle data to enforce these limits.

Go to **Settings → Devices & Services → OpenEVSE → Configure** and set the appropriate external sensor.

### Claims/overrides are not being applied

- Ensure you are targeting the correct entity or device ID in your service call.
- Another claim with higher priority may be overriding yours. Use `openevse.list_claims` to inspect all active claims.

---

## Solar PV Divert

### Divert is enabled but the charger isn't adjusting current

- Verify the **Grid Sensor** or **Solar Sensor** is configured and reporting valid values.
- The integration pushes sensor data to the charger on state changes. If your power sensor updates infrequently, data pushed to the charger may be stale.
- Confirm the charger's **Min Amps** setting allows the divert algorithm enough headroom to operate.

---

## RFID

### Learn RFID Tag button does nothing / tag is not registered

- Ensure firmware is **4.0.0+** (check the Controller Firmware sensor).
- The pairing mode has a timeout — scan your card immediately after pressing the button.

### RFID tag is scanned but charging doesn't start

- Confirm the **RFID Access** switch is **ON**.
- The tag must be registered on the charger. Use `openevse.get_rfid_users` to check registered tags.

---

## Advisory Notifications & Repairs

Firmware **5.1.0+** introduces advisory notifications on the charger. The integration automatically surfaces these in Home Assistant:

- **Repairs Dashboard**: When an active advisory notification is detected, an issue is automatically created under **Settings → System → Repairs**.
- **Acknowledging Notifications**: You can click into the repair issue and acknowledge (mute) the notification directly within Home Assistant, or call the `openevse.acknowledge_notification` service with the notification ID.
- **Notification Sensors**: You can track total active advisories and overall severity with `sensor.openevse_notification_count` and `sensor.openevse_notification_severity`.

---

## Reporting a Bug

When filing a bug report, please include:

1. **Integration version** (from HACS or the GitHub release tag)
2. **Home Assistant version**
3. **OpenEVSE firmware version** (from the Controller Firmware sensor)
4. **Home Assistant logs** filtered to `openevse`
5. **Diagnostics download** from **Settings → Devices & Services → OpenEVSE → Download Diagnostics**

[Open an issue →](https://github.com/firstof9/openevse/issues/new/choose)
