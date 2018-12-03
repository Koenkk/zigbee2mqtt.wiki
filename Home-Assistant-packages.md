
## zigbee2mqtt.yaml

``` yaml
####################################################################
##group
####################################################################
group:
  zigbee_group:
    view: no
    control: hidden
    name: Zigbee2mqtt
    entities:
      - input_boolean.zigbee_permit_join
      - timer.zigbee_permit_join
      - sensor.zigbee2mqtt_bridge_state
      - switch.zigbee2mqtt_main_join
      - automation.enable_zigbee_joining
      - automation.disable_zigbee_joining
      - automation.disable_zigbee_joining_by_timer
      - input_select.zigbee2mqtt_log_level
      - automation.zigbee2mqtt_log_level
###########################################################
##input_select
###########################################################
#input_select.zigbee2mqtt_debug_level
input_select:
  zigbee2mqtt_log_level:
    name: Zigbee2mqtt Log Level
    options:
     - debug
     - info
     - warn
     - error
    initial: info
    icon: mdi:format-list-bulleted
#####################################################################
##input_boolean:
#####################################################################
input_boolean:
  zigbee_permit_join:
    name: Allow devices to join
    initial: off
    icon: mdi:cellphone-wireless
#####################################################################
##timer
#####################################################################
timer:
  zigbee_permit_join:
    name: Time remaining
    duration: 120
#
#120 sec=2min
#Updated this to the number of seconds you wish
#####################################################################
##sensor
#####################################################################
sensor:
  - platform: mqtt
    name: Zigbee2mqtt Bridge state
    state_topic: "zigbee2mqtt/bridge/state"
    icon: mdi:router-wireless
####################################################################
##switch
#####################################################################
switch:

  - platform: mqtt
    name: "Zigbee2mqtt Main join"
    state_topic: "zigbee2mqtt/bridge/config/permit_join"
    command_topic: "zigbee2mqtt/bridge/config/permit_join"
    payload_on: "true"
    payload_off: "false"
#
#################################################################
##automation                                                    
#################################################################

automation:

# Change log without restast zigbee2mqtt
#automation.zigbee2mqtt_log_level
  - alias: Zigbee2mqtt Log Level
    initial_state: 'on'
    trigger:
      - platform: state
        entity_id: input_select.zigbee2mqtt_log_level
        to: debug
      - platform: state
        entity_id: input_select.zigbee2mqtt_log_level
        to: warn
      - platform: state
        entity_id: input_select.zigbee2mqtt_log_level
        to: error
      - platform: state
        entity_id: input_select.zigbee2mqtt_log_level
        to: info
    action:
      - service: mqtt.publish
        data:
          payload_template: '{{ states(''input_select.zigbee2mqtt_log_level'') }}'
          topic: zigbee2mqtt/bridge/config/log_level
#
  - id: enable_zigbee_join
    alias: Enable Zigbee joining
    hide_entity: true
    trigger:
      platform: state
      entity_id: input_boolean.zigbee_permit_join
      to: 'on'
    action:
    - service: mqtt.publish
      data:
        topic: zigbee2mqtt/bridge/config/permit_join
        payload: 'true'
    - service: timer.start
      data:
        entity_id: timer.zigbee_permit_join
#
  - id: disable_zigbee_join
    alias: Disable Zigbee joining
    trigger:
    - entity_id: input_boolean.zigbee_permit_join
      platform: state
      to: 'off'
    action:
    - data:
        payload: 'false'
        topic: zigbee2mqtt/bridge/config/permit_join
      service: mqtt.publish
    - data:
        entity_id: timer.zigbee_permit_join
      service: timer.cancel
#
  - id: disable_zigbee_join_timer
    alias: Disable Zigbee joining by timer
    hide_entity: true
    trigger:
    - platform: event
      event_type: timer.finished
      event_data:
        entity_id: timer.zigbee_permit_join
    action:
    - service: mqtt.publish
      data:
        topic: zigbee2mqtt/bridge/config/permit_join
        payload: 'false'
    - service: input_boolean.turn_off
      data:
        entity_id: input_boolean.zigbee_permit_join
#####################################################
```

#zigbee2mqtt map


######################################################
# How Generate zigbee2mqtt graphviz map in .png format
#######################################################
1. Install graphviz
```bash
sudo apt-get install graphviz
```
2. Enter
```bash
mosquitto_sub -V mqttv311 -C 1 -u 'USERNAME' -P 'PASSWORD' -h 127.0.0.1 -t zigbee2mqtt/bridge/networkmap/graphviz | sed -e 's/|EndDevice//' -e 's/|[^|]\+(.*)|/|/' -e 's/No [^|]\+|//' | sfdp -Tpng > /tmp/map.$(date +%Y%m%d%H%M%S).png
```
3. Open new ssh session
```bash
   mosquitto_pub -V mqttv311 -u 'USERNAME' -P 'PASSWORD' -h 127.0.0.1 -m "graphviz" -t zigbee2mqtt/bridge/networkmap
```
   File is created in /tmp/ make sure this path is whitelisted in Home assistant .
#
###########################################################
# Add this to Secrets
```.yaml
cmd_ready_to_get_create_zigbee2mqt_map: mosquitto_sub -V mqttv311 -C 1 -u 'USERNAME' -P 'PASSWORD' -h 127.0.0.1 -t zigbee2mqtt/bridge/networkmap/graphviz | sed -e 's/|EndDevice//' -e 's/|[^|]\+(.*)|/|/' -e 's/No [^|]\+|//' | sfdp -Tpng > /tmp/map.$(date +%Y%m%d%H%M%S).png

cmd_generate_zigbee2mqtt_map: mosquitto_pub -V mqttv311 -u 'USERNAME' -P 'PASSWORD' -h 127.0.0.1 -m "graphviz" -t zigbee2mqtt/bridge/networkmap
```
######################
# zigbee2mqt_camera
######################
Install imagemagic
```bash 
sudo apt-get install imagemagic 
```
Add this to secrets.yaml
```.yaml
cmd_ready_to_get_zigbee2mqt_camera: mosquitto_sub -V mqttv311 -C 1 -u 'USERNAME' -P 'PASSWORD' -h 127.0.0.1 -t zigbee2mqtt/bridge/networkmap/graphviz | sed -e 's/|EndDevice//' -e 's/|[^|]\+(.*)|/|/' -e 's/No [^|]\+|//' | sfdp -Tpng > /tmp/zigbee2mqtt_map.png
```
## zigbee2mqtt_map.yaml
``` .yaml
#######################################################
#script                                               #
#######################################################
script:
#
  zigbee2mqtt_generate_map:
    sequence:
      - service: shell_command.ready_to_get_create_zigbee2mqt_map
      - delay:
            seconds: 2
      - service: shell_command.generate_zigbee2mqtt_map
#
  zigbee2mqtt_generate_camera:
    sequence:
      - service: shell_command.ready_to_get_create_zigbee2mqt_map_camera
      - delay:
            seconds: 2
      - service: shell_command.generate_zigbee2mqtt_map
      - delay:
            seconds: 10
      - service: shell_command.convertimage_to_jpeg
##########################################################
#shell_command                                           #
##########################################################
shell_command:
  ready_to_get_create_zigbee2mqt_map: !secret cmd_ready_to_get_zigbee2mqt
#
  generate_zigbee2mqtt_map: !secret cmd_generate_zigbee2mqtt_map
###################
## Camera version
####################
  ready_to_get_create_zigbee2mqt_map_camera: !secret cmd_ready_to_get_zigbee2mqt_camera
#
  convertimage_to_jpeg: convert /tmp/zigbee2mqtt_map.png /tmp/zigbee2mqtt_map.jpg
##################################################################
# Camera
##################################################################
camera:
  - platform: local_file
    name: Zigbee2mqtt
    file_path: /tmp/zigbee2mqtt_map.jpg
###################################################################
```