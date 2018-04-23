*Before you start make sure you have a CC2531 USB sniffer flashed with CC2531ZNP-Pro-Secure_LinkKeyJoin.hex, if not first go to [Getting started](https://github.com/Koenkk/zigbee2mqtt/wiki/Getting-started).*

## 1. Setup
* Install [Node.js](https://nodejs.org/en/) (preferably version 9+)
* Clone the repository: `git clone https://github.com/Koenkk/zigbee2mqtt.git`
* Modify `data/configuration` according to your situation, everything in `user` will override `default`, E.G.
```yaml
default: 
  mqtt: 
    server: "mqtt://localhost"
    base_topic: zigbee2mqtt
  serial: 
    port: /dev/ttyACM0
  allowJoin: true
 
# User specific configuration
user: 
  serial:
    # Port of my CC2531 USB sniffer
    port: /dev/tty.usbmodem1421
  mqtt: 
    # Location of MQTT server
    server: "mqtt://192.168.1.3"
    # Optional: user and password are only required 
    # when your MQTT server requires authentication.
    user: my_mosquitto_user
    password: my_mosquitto_password
```
* Install dependencies: `npm install`
* Start bridge: `npm start`

## 2. Pairing devices
*Make sure that `allowJoin: true` in `configuration.yaml` otherwise new devices cannot join the network.*

#### Xiaomi
Different devices require different pairing methods. In case you get an `Error [ERR_UNHANDLED_ERROR]: Unhandled error. (Cannot get the Node Descriptor of the Device: 0x00158d0001720111)` you should try a different pairing method.
* Mostly MiJia: press and hold the reset button on the device for +- 5 seconds (until the blue light starts blinking). **IMPORTANT**: Release and start pressing the reset button every second. This keeps the device awake, otherwise pairing will **fail!**.
* Mostly Aqara: press and hold reset button on the device for +- 5 seconds (until the blue light starts blinking), release and wait.
* Most Aqara wall switches: press and hold the button on the device for +- 10 seconds (until the blue light starts blinking and stops blinking), release and wait.

#### IKEA TRADFRI
Factory reset the light bulb ([video](https://www.youtube.com/watch?time_continue=9&v=npxOrPxVfe0)). After resetting the bulb will automatically connect.

#### Philips Hue
Factory reset the light bulb ([HOWTO: Factory reset a Hue bulb](https://github.com/mozilla-iot/wiki/wiki/HOWTO:-Factory-reset-a-Hue-bulb#method-1---use-a-philips-hue-dimmer-switch)). After resetting the bulb will automatically connect.

Once you see something like `New device with address 0x00159d00016da0c8 connected!` in the log your device is paired.

When you finished pairing all your devices set `allowJoin: false` in `configuration.yaml` and restart the bridge.

## 3. (Optional) Device specific configuration
By default the device ID is used as MQTT topic (e.g. `0x00128d0001d9e1d2`). 
To give more meaningful names edit `configuration.yaml`.
Here you can also configure if the MQTT messages from a device will be retained.

``` yaml
devices: 
  "0x00158d0001d8e1d2": 
    friendly_name: switch_bedroom
    retain: false
  "0x00158d0001b79111": 
    friendly_name: sensor_bedroom
    retain: false
```

Once finished, restart bridge.

The bridge will log these names on startup, E.G.:
```
Currently 2 devices are joined:
switch_bedroom (0x00158d0001d8e1d2): WXKG01LM - Xiaomi MiJia wireless switch
sensor_bedroom (0x00158d0001b79111): WSDCGQ01LM - Xiaomi MiJia temperature & humidity sensor 
```