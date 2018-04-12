This page provides examples on how to integrate xiaomi-zb2mqtt with home-assistant.io.

See [Supported devices](https://github.com/Koenkk/xiaomi-zb2mqtt/wiki/Supported-devices) to find the model of your Xiaomi device.

### RTCGQ01LM
```yaml
binary_sensor:
  - platform: mqtt
    state_topic: "xiaomi/0x00158d00016da0c8/occupancy"
    payload_on: "motion"
    payload_off: "no_motion"
    availability_topic: "xiaomi/bridge/state"
    device_class: motion
```

### MCCGQ01LM
```yaml
binary_sensor:
  - platform: mqtt
    state_topic: "xiaomi/0x00158d0001c0e5af/state"
    payload_on: "open"
    payload_off: "closed"
    availability_topic: "xiaomi/bridge/state"
    device_class: opening
```

### WSDCGQ01LM
```yaml
sensor:
  - platform: mqtt
    state_topic: 'xiaomi/0x00158d0001b79111/temperature'
    availability_topic: "xiaomi/bridge/state"
    unit_of_measurement: '°C'
  - platform: mqtt
    state_topic: 'xiaomi/0x00158d0001b79111/humidity'
    availability_topic: "xiaomi/bridge/state"
    unit_of_measurement: '%'
```

### WXKG01LM
```yaml
automation:
  trigger:
    platform: mqtt
    topic: 'xiaomi/0x00158d0001d8e1d2/switch'
    payload: 'single' # Supports: 'single', 'double', 'triple', 'quadruple', 'many' and 'long'
```