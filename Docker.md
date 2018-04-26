It is possible to run zigbee2mqtt in a Docker container. 

First run the container, this will create the configuration directory. Change `configuration.yaml` according to your situation and start again.

Supported architectures are:

### amd64
```bash
docker run \
   -it \
   -v $(pwd)/data:/app/data \    # Directory where zigbee2mqtt stores it configuration
   --device=/dev/ttyACM0 \       # Location of CC2531 USB sniffer
   koenkk/zigbee2mqtt
```

### armv7hf
```bash
docker run \
   -it \
   -v $(pwd)/data:/app/data \    # Location where zigbee2mqtt stores it configuration
   --device=/dev/ttyACM0 \       # Location of CC2531 USB sniffer
   koenkk/zigbee2mqtt:armv7hf
```


