This output plugin enables you to publish your logging data to MQTT. MQTT is an IoT protocol that can be used in combination with Home Assistant, Domoticz, OpenHab or Homey. The MQTT plugin publishes all elements using the [MQTT Auto discovery guidelines](https://www.home-assistant.io/docs/mqtt/discovery/). When used in combination with Home Assistant this wil automatically create all sensors with appropriate units and icons within Home Assistent using the standaard MQTT integration. 

To use MQTT this autodiscovery make sure you enable this in your Home Assistant `configuration.yaml` file like:
```yaml
# Example configuration.yaml entry
mqtt:
  discovery: true
  discovery_prefix: homeassistant
```
TODO: Work in the config file