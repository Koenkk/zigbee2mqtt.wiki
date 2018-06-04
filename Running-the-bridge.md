*Before you start make sure you have a CC2531 USB sniffer flashed with CC2531ZNP-Pro-Secure_LinkKeyJoin.hex, if not first go to [Getting started](https://github.com/Koenkk/zigbee2mqtt/wiki/Getting-started).*

In case you want to run zigbee2mqtt in a Docker container see [Docker](https://github.com/Koenkk/zigbee2mqtt/wiki/Docker).

In case you want to run zigbee2mqtt together with Home Assistant via hassio, see the [hassio-zigbee2mqtt add-on](https://github.com/danielwelch/hassio-zigbee2mqtt).

For the sake of simplicity this guide assumes running on a Raspberry Pi 3 with Raspbian Stretch Lite, but will work on any Linux machine. 

*NOTE: [it is reported that Raspbian Jessie doesn't work](https://github.com/Koenkk/zigbee2mqtt/issues/67#issuecomment-392574987).*

## 1. Determine location of CC2531 USB sniffer
We first need to determine the location of the CC2531 USB sniffer. Connect the CC2531 USB to your Raspberry Pi. Most of the times the location of the CC2531 is `/dev/ttyACM0`. This can be verified by:

```bash
pi@raspberry:~ $ ls -l /dev/ttyACM0
crw-rw---- 1 root dialout 166, 0 May 16 19:15 /dev/ttyACM0  # <-- CC2531 on /dev/ttyACM0
```
## 2. Installing
```bash
# Setup Node.js repository
sudo curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

# Install Node.js
sudo apt-get install -y nodejs git make g++ gcc

# Verify that the correct nodejs and npm (automatically installed with nodejs) 
# version has been installed
node --version  # Should output v8.X.X (at time of writing v8.11.2)
npm --version  # Should output > 5.X.X (at time of writing 5.6.0)

# Clone zigbee2mqtt repository
sudo git clone https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt
sudo chown -R pi:pi /opt/zigbee2mqtt

# Install dependencies
cd /opt/zigbee2mqtt
npm install
```

If everything went correctly the output of `npm install` is similar to (the number of packages and seconds is probably different on your device):
```bash
node-pre-gyp info ok
added 383 packages in 111.613s
```

Note that the `npm install` produces some `warning` which can be ignored.

## 3. Configuring
Before we can start zigbee2mqtt we need to edit the `configuration.yaml` file. This file contains the configuration which will be used by zigbee2mqtt. 

Open the configuration file:
```bash
nano /opt/zigbee2mqtt/data/configuration.yaml
```

For a basic configuration, the default settings are probably good. The only thing we need to change is the MQTT server url and authentication (if applicable). This can be done by changing the section below in your `configuration.yaml`.

```yaml
# MQTT settings
mqtt:
  # MQTT base topic for zigbee2mqtt MQTT messages
  base_topic: zigbee2mqtt
  # MQTT server URL
  server: 'mqtt://localhost'
  # MQTT server authentication, uncomment if required:
  # user: my_user
  # password: my_password
```

Save the file and exit.

## 4. Starting zigbee2mqtt
Now that we have setup everything correctly we can start zigbee2mqtt.

```bash
cd /opt/zigbee2mqtt
npm start
```

When started successfully, you will see:
```bash
2018-5-18 20:35:07 INFO Starting zigbee-shepherd
2018-5-18 20:35:09 INFO zigbee-shepherd started
2018-5-18 20:35:09 INFO Currently 0 devices are joined:
2018-5-18 20:35:09 INFO Connecting to MQTT server at mqtt://localhost
2018-5-18 20:35:09 INFO zigbee-shepherd ready
2018-5-18 20:35:09 INFO Connected to MQTT server
```

Zigbee2mqtt can be stopped by pressing `CTRL + C`.

## 5. (Optional) Running as a daemon with supervisord
To run zigbee2mqtt as daemon (in background) and start it automatically on boot we will run zigbee2mqtt with [supervisord](http://supervisord.org/).

```bash
# Install supervisor
sudo apt-get install -y supervisor

# Create a supervisor configuration file for zigbee2mqtt
sudo nano /etc/supervisor/conf.d/zigbee2mqtt.conf
```

Add the following to this file:
```
[program:zigbee2mqtt]
directory=/opt/zigbee2mqtt
command=npm start
autostart=true
autorestart=true
stderr_logfile=/var/log/zigbee2mqtt.log
stdout_logfile=/var/log/zigbee2mqtt.log
user=pi
```

Save the file and exit.

```bash
# Notify supervisord to read new configuration file
sudo supervisorctl reread
sudo supervisorctl update
```

Zigbee2mqtt will now be started in the background and run automatically on boot. You can view the log of zigbee2mqtt by running:
```bash
tail -f /var/log/zigbee2mqtt.log
```

If everything is setup correctly, output will be similar to that of [Step 4](https://github.com/Koenkk/zigbee2mqtt/wiki/Running-the-bridge#4-starting-zigbee2mqtt).

It can now be started/stopped with:
```bash
sudo supervisorctl stop zigbee2mqtt
sudo supervisorctl start zigbee2mqtt
```
## 6. (For later) Update zigbee2mqtt to the latest version
To update zigbee2mqtt to the latest version, execute:

```sh
git checkout HEAD -- npm-shrinkwrap.json
git pull
rm -rf node_modules
npm install
```

## 7. Done!
Continue with [Pairing devices](https://github.com/Koenkk/zigbee2mqtt/wiki/Pairing-devices)