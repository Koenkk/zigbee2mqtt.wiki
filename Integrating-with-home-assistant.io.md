This page provides examples on how to integrate zigbee2mqtt bridge with home-assistant.io.

See [Supported devices](https://github.com/Koenkk/zigbee2mqtt/wiki/Supported-devices) to find the model of your Zigbee device.

### RTCGQ01LM
```yaml
binary_sensor:
  - platform: mqtt
    state_topic: "zigbee2mqtt/0x00158d00016da0c8"
    payload_on: "motion"
    payload_off: "no_motion"
    availability_topic: "zigbee2mqtt/bridge/state"
    device_class: motion
    value_template: '{{ value_json.occupancy }}'
    json_attributes:
      - battery
```

### MCCGQ01LM, MCCGQ11LM
```yaml
binary_sensor:
  - platform: mqtt
    state_topic: "zigbee2mqtt/0x00158d00016da0c8"
    payload_on: "open"
    payload_off: "closed"
    availability_topic: "zigbee2mqtt/bridge/state"
    device_class: door
    value_template: '{{ value_json.state }}'
    json_attributes:
      - battery
```

### WSDCGQ01LM
```yaml
sensor:
  - platform: mqtt
    state_topic: 'zigbee2mqtt/0x00158d0001b79111'
    unit_of_measurement: '°C'
    icon: mdi:temperature-celsius
    value_template: '{{ value_json.temperature }}'
    availability_topic: "zigbee2mqtt/bridge/state"
    json_attributes:
      - battery
  - platform: mqtt
    state_topic: 'zigbee2mqtt/0x00158d0001b79111'
    unit_of_measurement: '%'
    icon: mdi:water-percent
    value_template: '{{ value_json.humidity }}'
    availability_topic: "zigbee2mqtt/bridge/state"
    json_attributes:
      - battery
```

### WXKG01LM, WXKG11LM
```yaml
sensor:
  - platform: mqtt
    state_topic: "zigbee2mqtt/0x00158d0001b79111"
    icon: mdi:toggle-switch
    value_template: '{{ value_json.click }}'
    availability_topic: "zigbee2mqtt/bridge/state"
    json_attributes:
      - battery

automation:
  - alias: Respond to WXKG01LM or WXKG11LM events
    trigger:
      platform: mqtt
      topic: 'zigbee2mqtt/0x00158d0001b79111'
    condition: 
      condition: template
      # WXKG01LM supports: 'single', 'double', 'triple', 'quadruple', 'many' and 'long'
      # WXKG11LM supports: 'single', 'double', 'triple' and 'quadruple'
      value_template: "{{ 'single' == trigger.payload_json.click }}"
    action:
      service: light.turn_off
      entity_id: group.all_lights
```

### LED1545G12
```yaml
light:
  - platform: mqtt_json
    command_topic: "zigbee2mqtt/0x00158d0001b79111/set"
    brightness: true
    color_temp: true
    state_topic: "zigbee2mqtt/0x00158d0001b79111"
    availability_topic: "zigbee2mqtt/bridge/state"
```