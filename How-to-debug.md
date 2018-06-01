In case zigbee2mqtt isn't working as expected the following tips can help you in finding the problem.

### zigbee-shepherd debug logging 
To enable debug logging for zigbee-shepherd start zigbee2mqtt with: `DEBUG=zigbee-shepherd* npm start`. For more information about zigbee-shepherd debug logging see: [zigbee-shepherd debug messages](https://github.com/zigbeer/zigbee-shepherd/wiki#8-debug-messages).

### zigbee2mqtt debug logging
To enable debug logging for zigbee2mqtt start zigbee2mqtt with `DEBUG=zigbee2mqtt* npm start`. 

### All debug logging
To enable debug logging for both zigbee2mqtt and zigbee-shepherd start zigbee2mqtt with `DEBUG=* npm start`.

### Docker
To enable debug logging in the zigbee2mqtt Docker container add `-e DEBUG=*` to your `docker run` command.