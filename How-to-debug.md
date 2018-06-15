In case zigbee2mqtt isn't working as expected the following tips can help you in finding the problem.

Make sure you generated the [hash version](https://github.com/Koenkk/zigbee2mqtt/wiki/Running-the-bridge#31-optional-generate-hash-version). This will allow for identifying exactly which version you are running:
```
> zigbee2mqtt@0.1.0 start /Users/ciotlosm/git/zigbee2mqtt
> node index.js

2018-6-15 14:02:57 INFO Starting ... 0.1.0:3591f4f
2018-6-15 14:02:57 INFO Starting zigbee-shepherd
2018-6-15 14:02:57 INFO zigbee-shepherd started
```

## Change log level on startup
Using `DEBUG` environment variable will trigger 'debug' level to be applied across all zigbee2mqtt logging as well. 

### zigbee-shepherd debug logging 
To enable debug logging for zigbee-shepherd start zigbee2mqtt with: `DEBUG=zigbee-shepherd* npm start`. For more information about zigbee-shepherd debug logging see: [zigbee-shepherd debug messages](https://github.com/zigbeer/zigbee-shepherd/wiki#8-debug-messages).

### zigbee2mqtt debug logging
To enable debug logging for zigbee2mqtt add the following in your `configuration.yaml`

```
advanced:
  log_level: debug
```

### All debug logging
To enable debug logging for both zigbee2mqtt and zigbee-shepherd start zigbee2mqtt with `DEBUG=* npm start`.

### Docker
To enable debug logging in the zigbee2mqtt Docker container add `-e DEBUG=*` to your `docker run` command.

## Change log level during runtime 
Publish the log level on `zigbee2mqtt/bridge/config/log_level` topic.
This is not persistent (will not be saved to configuration.yaml). Possible messages are: 'error', 'warn', 'info', 'debug'