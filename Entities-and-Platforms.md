# Entities & Platforms

The OpenEVSE integration exposes entities across **9 platforms**. Entities marked with a firmware version badge require that firmware version or higher; they will be hidden/unavailable on older firmware.

---

## Sensors (`sensor`)

| Entity Name | Key | Unit | Notes |
| :--- | :--- | :--- | :--- |
| Station Status | `status` | — | Overall EVSE station state (e.g., `ready`, `charging`) |
| Charging Status | `state` | — | Current charging state |
| Charge Time Elapsed | `charge_time_elapsed` | seconds (shown in minutes) | Diagnostic |
| Current Power Usage (Actual) | `current_power` | W | Requires firmware **4.2.2+** |
| Current Power Usage (Calculated) | `charging_power` | W | Calculated from V × A |
| Charging Voltage | `charging_voltage` | V | |
| Charging Current | `charging_current` | mA (shown as A) | |
| Usage this Session | `usage_session` | Wh (shown as kWh) | HA Energy dashboard compatible |
| Total Usage | `usage_total` | kWh | HA Energy dashboard compatible |
| Usage (Today) | `total_day` | kWh | Requires firmware **3.0.0+**; disabled by default |
| Usage (Week) | `total_week` | kWh | Requires firmware **3.0.0+**; disabled by default |
| Usage (Month) | `total_month` | kWh | Requires firmware **3.0.0+**; disabled by default |
| Usage (Year) | `total_year` | kWh | Requires firmware **3.0.0+**; disabled by default |
| Ambient Temperature | `ambient_temperature` | °C | |
| IR Temperature | `ir_temperature` | °C | Disabled by default |
| RTC Temperature | `rtc_temperature` | °C | Disabled by default |
| ESP32 Temperature | `esp_temperature` | °C | Disabled by default |
| WiFi Signal Strength | `wifi_signal` | dBm | Diagnostic |
| WiFi Firmware Version | `wifi_firmware` | — | Diagnostic |
| Controller Firmware | `openevse_firmware` | — | Diagnostic |
| Protocol Version | `protocol_version` | — | Diagnostic; disabled by default |
| Service Level | `service_level` | — | Diagnostic |
| Max Amps | `max_amps` | A | Diagnostic |
| Min Amps | `min_amps` | A | Diagnostic |
| Current Capacity | `current_capacity` | A | Diagnostic |
| Max Current | `max_current` | A | Diagnostic |
| Override State | `override_state` | — | Requires firmware **4.1.0+**; Diagnostic |
| PV Available Current | `available_current` | A | Solar divert data |
| PV Smoothed Available Current | `smoothed_available_current` | A | Solar divert data |
| PV Charge Rate | `charge_rate` | A | Solar divert data |
| Shaper Power | `shaper_live_power` | W | Requires firmware **4.1.0+**; disabled by default |
| Shaper Current Available | `shaper_available_current` | A | Requires firmware **4.1.0+**; disabled by default |
| Shaper Max Power | `shaper_max_power` | W | Requires firmware **4.1.0+**; disabled by default |
| Divert Mode | `divertmode` | — | Diagnostic |
| Sensor Scale | `ammeter_scale_factor` | — | Diagnostic; disabled by default |
| Vehicle Battery Level | `vehicle_soc` | % | Requires firmware **4.1.0+**; pushed from external sensor |
| Vehicle Range | `vehicle_range` | km | Requires firmware **4.1.0+**; pushed from external sensor |
| Vehicle Charge Completion | `vehicle_eta` | Timestamp | Requires firmware **4.1.0+**; pushed from external sensor |
| GFCI Trip Count | `gfi_trip_count` | — | Diagnostic counter (total_increasing) |
| No Ground Trip Count | `no_gnd_trip_count` | — | Diagnostic counter (total_increasing) |
| Stuck Relay Trip Count | `stuck_relay_trip_count` | — | Diagnostic counter (total_increasing) |
| Notification Count | `notifications_count` | — | Diagnostic; active advisory notifications count (requires firmware **5.1.0+**) |
| Notification Severity | `notifications_severity` | — | Diagnostic; highest severity: `none`, `info`, `warning`, `error` (requires firmware **5.1.0+**) |

---

## Binary Sensors (`binary_sensor`)

| Entity Name | Key | Device Class | Notes |
| :--- | :--- | :--- | :--- |
| Vehicle Connected | `vehicle` | `plug` | |
| Manual Override | `manual_override` | `power` | |
| Divert Active | `divert_active` | `power` | |
| Shaper Active | `shaper_active` | `power` | |
| Limit Active | `has_limit` | `power` | Disabled by default |
| OTA Update | `ota_update` | `update` | Diagnostic; disabled by default |
| MQTT Connected | `mqtt_connected` | `connectivity` | Diagnostic; disabled by default |
| Ethernet Connected | `using_ethernet` | `connectivity` | Diagnostic; disabled by default |
| Shaper Updated | `shaper_updated` | — | Diagnostic; disabled by default |
| Vehicle Range Miles | `mqtt_vehicle_range_miles` | — | Diagnostic; disabled by default |

---

## Switches (`switch`)

| Entity Name | Key | Firmware | Notes |
| :--- | :--- | :--- | :--- |
| Sleep Mode | `state` | Any | Legacy toggle; disabled by default |
| Sleep Mode (new) | `state` | **4.1.0+** | Claims-based toggle; disabled by default |
| Manual Override | `manual_override` | **4.1.0+** | |
| Solar PV Divert | `divert_active` | **4.1.0+** | |
| Current Shaper | `shaper_active` | **4.1.0+** | |
| RFID Access | `rfid_enabled` | **4.1.4+** | Config category |
| Vehicle Range Miles | `mqtt_vehicle_range_miles` | Any | Toggle range unit reported via MQTT |

---

## Buttons (`button`)

| Entity Name | Key | Firmware | Notes |
| :--- | :--- | :--- | :--- |
| Restart WiFi | `restart_wifi` | Any | Config category |
| Restart EVSE | `restart_evse` | Any | Config category |
| Learn RFID Tag | `add_rfid_tag` | **4.0.0+** | Puts charger in RFID pairing mode |
| Stuck-Relay Recovery | `stuck_relay_recovery` | Controller **9.3.0+** | Diagnostic category; attempts stuck-relay recovery sequence |
| Reset Energy Meter | `reset_energy_meter` | **4.0.0+** | Config category; performs soft reset of energy meter |

---

## Select (`select`)

| Entity Name | Key | Options | Firmware | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Charge Rate | `max_current_soft` | Dynamic (1–48 A) | Any | Config category; disabled by default |
| Override State | `override_state` | `active`, `auto`, `disabled` | **4.1.0+** | Config category |
| Divert Mode | `divertmode` | `fast`, `eco` | Any | |

---

## Number (`number`)

| Entity Name | Key | Unit | Range | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Charge Rate | `max_current_soft` | A | 1–48 | Config category; preferred over the Select for slider UI |

---

## Light (`light`)

| Entity Name | Key | Firmware | Notes |
| :--- | :--- | :--- | :--- |
| LED Brightness | `led_brightness` | **4.1.0+** | Controls charger LED/display brightness; Config category |

---

## Calendar (`calendar`)

| Entity Name | Firmware | Notes |
| :--- | :--- | :--- |
| Schedule | **4.0.0+** | View, create, and delete scheduled charging events. See [Scheduling](Scheduling). |

---

## Update (`update`)

| Entity Name | Notes |
| :--- | :--- |
| OpenEVSE Update | Detects new WiFi firmware releases via GitHub API, shows release notes, and installs updates OTA. See [Firmware Updates](Firmware-Updates). |

---

## Diagnostics

The integration supports the Home Assistant [Diagnostics](https://www.home-assistant.io/integrations/diagnostics/) feature. You can download a diagnostics report from:

**Settings → Devices & Services → OpenEVSE → Download Diagnostics**

This report is useful to include when filing bug reports.
