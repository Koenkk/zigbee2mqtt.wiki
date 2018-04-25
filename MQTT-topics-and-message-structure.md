This page describes which MQTT topics are used by zigbee2mqtt. Note that the base topic (by default `zigbee2mqtt`) is configurable in the zigbee2mqtt `configuration.yaml`.

### `zigbee2mqtt/bridge/state`
zigbee2mqtt publishes the bridge state to this topic. Possible message are:
* `online`: published when the bridge is running (on startup)
* `offline`: published right before the bridge stops

### `zigbee2mqtt/bridge/config/permit_join`
Allows you to permit joining of new devices via MQTT. This is not persistent (will not be saved to `configuration.yaml`). Possible messages are:
* `true`: permit joining of new devices
* `false`: disable joining of new devices

### `zigbee2mqtt/<DEVICE_ID>`
Where `<DEVICE_ID>` is E.G. `0x00158d0001b79111`. Message published by zigbee2mqtt are *always* in a JSON format. Each device produces a different JSON message, **some** examples:

**Xiaomi MiJia temperature & humidity sensor (WSDCGQ01LM)**
```json
{
  "temperature": 27.34,
  "humidity": 44.72
}
```

**Xiaomi MiJia wireless switch (WXKG01LM)**
```json
{
  "click": "double"
}
```

**Xiaomi MiJia human body movement sensor (RTCGQ01LM)**
```json
{
  "occupancy": true
}
```

**Philips Hue Go (7146060PH)**
```json
```
Temperature/
 
