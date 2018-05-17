*Before you start make sure you have a CC2531 USB sniffer flashed with CC2531ZNP-Pro-Secure_LinkKeyJoin.hex, if not first go to [Getting started](https://github.com/Koenkk/zigbee2mqtt/wiki/Getting-started).*

For the sake of simplicity this guide assumes running on a Raspberry Pi, but will work on any Linux machine.

## 1. Determine location of CC2531 USB sniffer
We first need to determine the location of the CC2531 USB sniffer. Connect the CC2531 USB to your Raspberry Pi. Most of the times the location of the CC2531 is `/dev/ttyACM0`. This can be verified by:

```bash
pi@raspberry:~ $ ls -l /dev/ttyACM0
crw-rw---- 1 root dialout 166, 0 May 16 19:15 /dev/ttyACM0  # <-- CC2531 on /dev/ttyACM0
```
## 2. Setup
*NOTE: In case you want to run zigbee2mqtt in a Docker container see [Docker](https://github.com/Koenkk/zigbee2mqtt/wiki/Docker)*

```bash
# Setup Node.js repository
sudo curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

# Install Node.js
sudo apt-get install nodejs

# Clone zigbee2mqtt repository and install dependencies
cd /opt
git clone https://github.com/Koenkk/zigbee2mqtt.git
cd zigbee2mqtt
npm install

# Modify configuration.yaml according to your situation
nano data/configuration.yaml

# Start zigbee2mqtt
npm start
```

## 3. Pairing devices
*Make sure that `permit_join: true` is set in `configuration.yaml` otherwise new devices cannot join the network!*

First check if your device is supported: [Supported devices](https://github.com/Koenkk/zigbee2mqtt/wiki/Supported-devices).

Once you see something like `New device with address 0x00159d00016da0c8 connected!` in the log your device is paired.

When you finished pairing all your devices set `permit_join: false` in `configuration.yaml` and restart the bridge.

#### Xiaomi
Different devices require different pairing methods. In case you get an `Error [ERR_UNHANDLED_ERROR]: Unhandled error. (Cannot get the Node Descriptor of the Device: 0x00158d0001720111)` you should try a different pairing method.
* Most MiJia devices: press and hold the reset button on the device for +- 5 seconds (until the blue light starts blinking). **IMPORTANT**: Release and start pressing the reset button every second. This keeps the device awake, otherwise pairing will **fail!**.
* Most Aqara devices: press and hold reset button on the device for +- 5 seconds (until the blue light starts blinking), release and wait.
* Most Aqara wall switches: press and hold the button on the device for +- 10 seconds (until the blue light starts blinking and stops blinking), release and wait.

#### Belkin WeMo smart LED bulb
[Resetting or Restoring the Wemo® Smart LED Bulb, F7C033](http://www.belkin.com/us/support-article?articleNum=116178)

#### IKEA TRADFRI
Factory reset the light bulb ([video](https://www.youtube.com/watch?v=npxOrPxVfe0)). After resetting the bulb will automatically connect. While pairing, keep the bulb close the the CC2531 USB sniffer.

#### Philips Hue
Factory reset the light bulb see [HOWTO: Factory reset a Hue bulb](https://www.youtube.com/watch?v=qvlEAELiJKs). After resetting the bulb will automatically connect. 

* This is also possible with the [Tradfri Remote Control](https://www.ikea.com/us/en/images/products/tradfri-remote-control__0489469_PE623665_S4.JPG) by pressing and holding the reset button on the bottom of the remote (next to the battery).
* For the 7146060PH (Philips Hue Go), after the blinking light (Step four in the video), press and keep holding the button on the bottom until the device is paired. While holding the button the Hue Go will give you a nice light show :smile:.

#### PLUG EDP RE:DY
Factory reset the plug (hold the switch button for >10sec). After resetting the switch will automatically connect.

## 4. (Optional) Device specific configuration
The `configuration.yaml` allows to set device specific configuration. The following options are available:
* `friendly_name`: Used in the MQTT topic of a device. By default this is the device ID (e.g. `0x00128d0001d9e1d2`).
* `retain`: Retain MQTT messages of this device.
* `occupancy_timeout`: Timeout (in seconds) after the `occupancy: false` message is sent, only available for RTCGQ01LM and RTCGQ11LM. If not set, the timeout is 60 seconds.
* `qos`: QoS level for MQTT messages of this device. [What is QoS?](https://www.npmjs.com/package/mqtt#about-qos)

Example:
``` yaml
devices: 
  '0x00158d0001d82999':
    friendly_name: 'my_occupancy_sensor'
    retain: true
    occupancy_timeout: 20
    qos: 1
```

Once finished, restart bridge.

The bridge will log the `frienldy_name` on startup, e.g.:
```
Currently 2 devices are joined:
switch_bedroom (0x00158d0001d8e1d2): WXKG01LM - Xiaomi MiJia wireless switch
sensor_bedroom (0x00158d0001b79111): WSDCGQ01LM - Xiaomi MiJia temperature & humidity sensor 
```