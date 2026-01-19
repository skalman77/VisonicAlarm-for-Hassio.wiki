# Automation Examples

## Arm Away when everyone leaves

```yaml
automation:
  - alias: "Arm alarm when everyone leaves"
    trigger:
      - platform: state
        entity_id: group.all_persons
        to: 'not_home'
        for: '00:05:00'
    action:
      - service: alarm_control_panel.alarm_arm_away
        target:
          entity_id: alarm_control_panel.visonic_alarm
        data:
          code: '1234'
```

## Disarm when someone arrives home

```yaml
automation:
  - alias: "Disarm alarm when someone arrives"
    trigger:
      - platform: state
        entity_id: group.all_persons
        to: 'home'
    condition:
      - condition: state
        entity_id: alarm_control_panel.visonic_alarm
        state: 'armed_away'
    action:
      - service: alarm_control_panel.alarm_disarm
        target:
          entity_id: alarm_control_panel.visonic_alarm
        data:
          code: '1234'
```

## Notify if door opens while armed

```yaml
automation:
  - alias: "Door opened while armed"
    trigger:
      - platform: state
        entity_id: binary_sensor.visonic_alarm_contact_1
        to: 'on'
    condition:
      - condition: state
        entity_id: alarm_control_panel.visonic_alarm
        state: 'armed_away'
    action:
      - service: notify.mobile_app
        data:
          message: "Warning! Door opened while alarm is armed!"
```
