Zigbee2mqtt is setup in a way that new devices can be supported easily. This page will guide you through the process. In case your require any help please create an issue [here](https://github.com/Koenkk/zigbee2mqtt/issues).

## 1. Pairing the device with zigbee2mqtt.
The first step is to pair the device with zigbee2mqtt. It should be possible to pair your unsupported device out of the box because zigbee2mqtt can pair with any zigbee device. You need to find out how to bring your device into pairing mode, most of the times via a factory reset. For some vendors this is already documented [here](https://github.com/Koenkk/zigbee2mqtt/wiki/Running-the-bridge#xiaomi).

Once you successfully paired the device you will see something like:
```
2018-5-1 18:06:41 INFO New device with address 0x00158d0001b79111 connected!
2018-5-1 18:06:42 WARN Device with modelID 'lumi.sens' is not supported.
2018-5-1 18:06:42 WARN Please create an issue on https://github.com/Koenkk/zigbee2mqtt/issues to add support for your device
```

*NOTE: Make sure that `permit_join: true` is set in `configuration.yaml` otherwise new devices cannot join the network.*

## 2. Adding your device to `lib/devices.js`
The next step is the to add an entry of your device to `lib/devices.js`. In order to provide support for E.G. the `lumi.sens` from step 1 you would add:
```js
'lumi.sens': {  // The model ID from: Device with modelID 'lumi.sens' is not supported.
    model: 'WSDCGQ01LM', // Vendor model number, look on the device for a model number
    vendor: 'Xiaomi', // Vendor of the device (only used for wiki and startup logging)
    description: 'MiJia temperature & humidity sensor ', // Description of the device, copy from vendor site. (only used for wiki and startup logging)
    supports: 'temperature and humidity', // Actions this device supports (only used for wiki)
    homeassistant: [homeassistant.sensor_temperature, homeassistant.sensor_humidity] // Optional, home assistant configuration for this device (required if you want to create a pull request) 
},
```

Once finished, restart zigbee2mqtt and trigger some actions on the device. You will see messages like:
```
2018-5-1 18:19:41 WARN No converter available for 'WSDCGQ01LM' with cid 'msTemperatureMeasurement' and type 'attReport'
2018-5-1 18:19:41 WARN Please create an issue on https://github.com/Koenkk/zigbee2mqtt/issues with this message.
```

## 3. Adding converter(s) for your device to `lib/converters/zigbee2mqtt.js`
In order to parse the messages of your zigbee device we need to add converter(s) to `lib/converters/zigbee2mqtt.js`.

For E.G. the following message
```
2018-5-1 18:19:41 WARN No converter available for 'WSDCGQ01LM' with cid 'msTemperatureMeasurement' and type 'attReport'
2018-5-1 18:19:41 WARN Please create an issue on https://github.com/Koenkk/zigbee2mqtt/issues with this message.
```

You would add to `lib/converters/zigbee2mqtt.js`:
```js
{
    devices: ['WSDCGQ01LM'],
    cid: 'msTemperatureMeasurement',
    type: 'attReport',
    convert: (msg) => {return {temperature: parseFloat(msg.data.data['measuredValue']) / 100.0}}
},
```

To find out the structure of the message and which attributes you need to grab from the message you could first start with:
```js
{
    devices: ['WSDCGQ01LM'],
    cid: 'msTemperatureMeasurement',
    type: 'attReport',
    convert: (msg) => console.log(msg.data)
},
```

Repeat until your device does not produce any more log messages like:
```
2018-5-1 18:19:41 WARN No converter available for 'WSDCGQ01LM' with cid 'msTemperatureMeasurement' and type 'attReport'
2018-5-1 18:19:41 WARN Please create an issue on https://github.com/Koenkk/zigbee2mqtt/issues with this message.
```

## 4. Done!
Now it's time to submit a pull request so this device is supported out of the box by zigbee2mqtt. :smiley: