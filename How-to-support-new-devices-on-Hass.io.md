1. Enable access to your Hass.io host following these instructions
https://developers.home-assistant.io/docs/en/hassio_debugging.html

2. Connect to your Hass.io host
`ssh root@hassio.local -p 22222`
`logon`

3. Identify the container id of zigbee2mqtt
`docker ps`
look for IMAGE dwelch2101/zigbee2mqtt-armhf and its corresponding CONTAINER ID
example:**622baa375aa1**

4. Enter the running container (replace the below container id with yours)
`docker exec -it 622baa375aa1 bash`

5. You are now inside the zigbee2mqtt container and can edit files following:
https://github.com/Koenkk/zigbee2mqtt/wiki/How-to-support-new-devices

6. After making required modifications restart the container for the changes to take effect
`exit`
`docker restart 622baa375aa1`

Be aware that changes are not persistent, any changes that recreate the docker container HASSIO will result in the changes being lost so make sure you request modifications are provided back to the project for integration.