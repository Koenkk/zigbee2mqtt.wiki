This page provides examples on how to integrate xiaomi-zb2mqtt with home-assistant.io.

See [Supported devices](https://github.com/Koenkk/xiaomi-zb2mqtt/wiki/Supported-devices) to find the model of your Xiaomi device.

### RTCGQ01LM
```yaml
binary_sensor:
  - platform: mqtt
    state_topic: "xiaomi/0x00158d00016da0c8"
    payload_on: "motion"
    payload_off: "no_motion"
    availability_topic: "xiaomi/bridge/state"
    device_class: motion
    value_template: '{{ value_json.occupancy }}'
    json_attributes:
      - battery
```

### MCCGQ01LM
```yaml
binary_sensor:
  - platform: mqtt
    state_topic: "xiaomi/0x00158d00016da0c8"
    payload_on: "open"
    payload_off: "closed"
    availability_topic: "xiaomi/bridge/state"
    device_class: door
    value_template: '{{ value_json.state }}'
    json_attributes:
      - battery
```

### WSDCGQ01LM
```yaml
sensor:
  - platform: mqtt
    state_topic: 'xiaomi/0x00158d0001b79111'
    unit_of_measurement: '°C'
    icon: mdi:temperature-celsius
    value_template: '{{ value_json.temperature }}'
    availability_topic: "xiaomi/bridge/state"
    json_attributes:
      - battery
  - platform: mqtt
    state_topic: 'xiaomi/0x00158d0001b79111'
    unit_of_measurement: '%'
    icon: mdi:water-percent
    value_template: '{{ value_json.humidity }}'
    availability_topic: "xiaomi/bridge/state"
    json_attributes:
      - battery
```

### WXKG01LM
```yaml
sensor:
  - platform: mqtt
    state_topic: "xiaomi/0x00158d0001b79111"
    icon: mdi:toggle-switch
    value_template: '{{ value_json.click }}'
    availability_topic: "xiaomi/bridge/state"
    json_attributes:
      - battery

automation:
  - alias: Respond to WXKG01LM events
    trigger:
      platform: mqtt
      topic: 'xiaomi/0x00158d0001b79111'
    condition: 
      condition: template
      # Supports: 'single', 'double', 'triple', 'quadruple', 'many' and 'long'
      value_template: "{{ 'single' == trigger.payload_json.click }}"
    action:
      service: light.turn_off
      entity_id: group.all_lights
```