# Entities & States

## Alarm Control Panel
Example entity:
- `alarm_control_panel.visonic_alarm`

Supported states:
- `disarmed`
- `armed_home`
- `armed_away`
- `arming`
- `pending` (entry delay)
- `triggered`

## Binary Sensors (Zones / Contacts)
Example entities:
- `binary_sensor.visonic_alarm_contact_1`
- `binary_sensor.visonic_alarm_contact_2`

States:
- `on` → open / triggered
- `off` → closed / idle
