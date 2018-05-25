The following configuration options are available in `data/configuration.yaml`.

```yaml
# Required: Home Assistant integration (MQTT discovery)
homeassistant: false

# Required: Allow new devices to join
permit_join: true

# Required: MQTT settings
mqtt:
  # Required: MQTT base topic for zigbee2mqtt MQTT messages
  base_topic: zigbee2mqtt
  # Required: MQTT server URL
  server: 'mqtt://localhost'
  # Optional: MQTT server authentication user
  user: my_user
  # Optional: MQTT server authentication password
  password: my_password
 
# Required: Serial settings
serial:
  # Required: Location of CC2531 USB sniffer
  port: /dev/tty.usbmodem1411

# Optional: advanced settings
advanced:
  # Optional: ZigBee pan ID
  pan_id: 0x1a62
  # Optional: ZigBee channel
  channel: 11

```