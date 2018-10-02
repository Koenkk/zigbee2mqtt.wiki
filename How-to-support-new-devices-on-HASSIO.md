1. Enable access to your HASSIO host following these instructions
https://developers.home-assistant.io/docs/en/hassio_debugging.html

2. Connect to your HASSIO host
`_ssh root@hassio.local -p 22222_`
`_logon_`

3. Identify the container id of zigbee2mqtt
`_docker ps_`
look for IMAGE dwelch2101/zigbee2mqtt-armhf and its corresponding CONTAINER ID
example:"**622baa375aa1**"

Enter the running container (replace the below container id with yours)
`_docker exec -it 622baa375aa1 bash_`

You are now inside the zigbee2mqtt container and can edit files following:
https://github.com/Koenkk/zigbee2mqtt/wiki/How-to-support-new-devices

After making required modifications restart the container for the changes to take effect
`_exit_`
`_docker restart 622baa375aa1_`

Be aware that changes are not persistent, any changes that recreate the docker container HASSIO will result in the changes being lost so make sure you request modifications are provided back to the project for integration.