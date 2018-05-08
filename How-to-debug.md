In case zigbee2mqtt isn't working as expected the following tips can help you in debugging.

### Enable zigbee-shepherd debug logging 
To enable debug logging for zigbee-shepherd start zigbee2mqtt with: `DEBUG=zigbee-shepherd* npm start`. For more information about zigbee-shepherd debug logging see: [zigbee-shepherd debug messages](https://github.com/zigbeer/zigbee-shepherd/wiki#8-debug-messages).

### Enable zigbee2mqtt debug logging
To enable debug logging for zigbee2mqtt start zigbee2mqtt with `DEBUG=zigbee2mqtt* npm start`. 

### Enable all debug logging
To enable debug logging for both zigbee2mqtt and zigbee-shepherd start zigbee2mqtt with `DEBUG=* npm start`.