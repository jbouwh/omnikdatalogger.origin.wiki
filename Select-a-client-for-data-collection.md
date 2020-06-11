Omnik data logger supports multiple methods to collect data. The main question is which client te choose. There are twe types of clients:
- Polling for data: polling clients are `omnikportal`, `solarmanpv` and `tcpclient`
- Pushed based processing of intercepted logger messages: `localproxy`

## Polling clients
If you have an Omnikportal account, you can use the `omnikportal` and `solarmanpv` clients. Set up requires a username and password. The `interval` key in the `default` section has to set. The Omnik portal credentials are probably set during the installation of your inverter when registering your datalogger. If you forgot your password, you can try to reset it. Be aware that your password is stored in plain text on the Omnik servers. So always use a random password.

The `tcpclient` is also polled at a regular interval, but is trying to access your inverter directly. Not all inverter logger modules are compatibel with this client. If your datalogger supports direct access this means you can decide your self how often your inverter data is polled. You will get detailed information and still will be able to use omnikportal as well. So this client is preferred if this works for you.

### `tcpclient` client
Note: The `tcpclient` was not tested on a real datalogger, but by simulation. The plant id section in the configuration is used by Omnik data logger to store inverter serial number, logger serial number, ip address (and pvoutput system_id). Use the plant id from omnik portal or choose one you self and create the section. Make a section for each logger.
In the section `tcpclient` configure the key `plant_id_list` with a list of all plant id's. The `tcpclient` will only allow data from inverters that are configured.

Example for config.ini:
```ini
[plugins]
client = tcpclient
[tcpclient]
plant_id_list = 123
[123]
inverter_address = 192.168.1.1
logger_sn = 123456789
inverter_port = 8899
inverter_sn = NLxxxxxxxxxxxxxx
# Override sys_id for pvoutput.org
sys_id = <YOUR SYSTEM ID>
```
The `logger_sn` will be used to make the request to `inverter_address`. The `inverter_sn` will be checked against the serial number of the inverter.

### `omnikportal` client
To use the `omnikportal` client set this as client plugin in the section `[plugins]'
This client only requires a username and password. This API is secure but is less accurate when it comes to reporting of the current power. Further this API only gives the general logging information, not the details.


## Pushing client
When using the command line, you must set an positive interval or else the client will stop after receiving and processing one data package.