> See for more details on the client settings the  [README.md](https://github.com/jbouwh/omnikdatalogger#client-settings) for detailed information about the settings in the configuration
# `localproxy` client setup
The `localproxy` client requires at least one `localproxy` plugin te be setup.
## Choose the localproxy client plugin(s) to use
The local proxy client can process the intercepted inverters logging. There are three approaches to achieve this:
1. Listen directly to the inverters traffic. This requires rerouting and Network Address Translation in your local network.
2. Subscribe to an object created using `omnikloggerproxy.py`. Here you can subscribe to an MQTT attribute of use the built-in HASSAPI of AppDaemon.

To be able to listen to your inverters messages you should know that your inverter sends about every 305 seconds a data message to the internet over TCP port 10004. This might be different for your inverter, but mine (Omniksol 3K-TL) is acting this way. If you want to use Omnik data logger with the standard Home Assistant OS image, it is difficult to configure NAT, because it is not supported to configure iptables with Network Address Translation within a docker container. For that reason the `omnikloggerproxy.py` script was created. The idea is to set this up on a Raspberry Pi running linux, NAS system or router that is able to do the trick. The `omnikloggerproxy.py` script can read the raw data and push it to MQTT. Additional it can also forward the raw data to cloud, so you can retain the classic data logging.
### Prepare for data interception / setup `omnikloggerproxy.py`
Read [this page](https://jbsoft.nl/site/omnik-datalogger/logger-interception-using-omnik-datalogger/) to learn more about the interception of the inverters datalogging, forwarding to MQTT or TCP.
> Omnik data logger `localproxy` plugin cannot directy proces your inverters data without Network Address Translation.
## Setup configuration for `localproxy`
Add the [`client` key the section **plugins** and set its value to **localproxy**](https://github.com/jbouwh/omnikdatalogger#localproxy-client-settings-under-localproxy-in-appsyaml-or-solarmanpv-configini-configuration-options).
This section should have a key **plant_id_list** containing a list of the plants that are to be processed.

Each id should correspond with the **plant_id** stored at witch your logger data is stored at omnik portal. To find the plant_id, login to the omnik portal and find the pid in the URL.
> See for more details the [README.md](https://github.com/jbouwh/omnikdatalogger#plant-specific-settings-under-plant_id-in-appsyaml-or-plant_id-configini-configuration-options)
### Config `tcp_proxy` plugin
This plugin listens to (forwarded) inverter traffic at TCP port 10004. The section **tcp_proxy** needs to be added to the configuration with the **listen_address** and **listen_port**.
> See for more details the [README.md](https://github.com/jbouwh/omnikdatalogger#tcp_proxy-plugin-for-the-localproxy-client-under-tcp_proxy-in-appsyaml-or-tcp_proxy-configini-configuration-options)

### Config `mqtt_proxy` plugin
### Config `hassapi` plugin

# `tcpclient` client setup

# `omnikportal` client setup

# `solarmanpv` client setup
