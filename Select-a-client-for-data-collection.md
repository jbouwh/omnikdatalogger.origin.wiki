You need to tell Omnik data logger how to process your inverters logging so. Omnik data logger supports multiple methods to collect data.  What client you can use depends on the inverter type and the possiblities you have in interception the logger traffic. Older inverters (First generation) not be accessed directly, some newer inverters have a direct interface at port 8899 than can be used. If you registered your inverter at https://www.omnikportal.com, you can also grab your data via the omnikportal or SolarmanPV API.

There are two client catagories:
- The client is **polling** for data. Polling clients are `omnikportal`, `solarmanpv` and `tcpclient`
- The client is **pushed** by intercepted logger messages. The `localproxy` belongs to this catagory.

## Polling clients
If you have an Omnikportal account, you can use the `omnikportal` and `solarmanpv` clients. Set up requires a username and password. The `interval` key in the `default` section has to set. The Omnik portal credentials are probably set during the installation of your inverter when registering your datalogger. If you forgot your password, you can try to reset it. Be aware that your password is stored in plain text on the Omnik servers. So always use a random password.

The `tcpclient` is also polled at a regular interval, but is trying to access your inverter directly. Not all inverter logger modules are compatibel with this client. If your datalogger supports direct access this means you can decide your self how often your inverter data is polled. You will get detailed information and still will be able to use omnikportal as well. So this client is preferred if this works for you.

### `tcpclient` client
To use the `tcpclient` client set this as `client` plugin in the section `[plugins]`
> Note: The `tcpclient` was not tested on a real datalogger, but by simulation.

The plant id section in the configuration is used by Omnik data logger to store inverter serial number, logger serial number, ip address (and pvoutput system_id). Use the plant id from omnik portal or choose one you self and create the section. Make a section for each logger.
In the section `tcpclient` configure the key `plant_id_list` with a list of all plant id's. The `tcpclient` will poll the configured plants and only accept data from inverters if the serial number matches the one that is configured for the inverter that is polled.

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

***

### [Continue configuring the `tcpclient` client](Omnik-data-logger-Client-setup#tcpclient-client-setup)

***

### `omnikportal` client
To use the `omnikportal` client set this as `client` plugin in the section `[plugins]`
This client only requires a username and password. This API is secure but is less accurate when it comes to reporting of the current power. Further this API only gives the general logging information, not the details.

***

### [Continue configuring the `omnikportal` client](Omnik-data-logger-Client-setup#omnikportal-client-setup)

***

### `solarmanpv` client
To use the `solarmanpv` client set this as `client` plugin in the section `[plugins]`
Like the `omnikportal` client the `solarmanpv` client needs a username and password. An advantage to the omnikportal client might be the better quality of the returned current power and a better API stability. Disadvantage is that this API is not secure since the data is not encrypted and the password is send as MD5 hash, which is not secure. Additional you will need to configure the plant Id's that are accessible with your account. The API documentation is not available. No service was discovered to get the plant id. You can find the plant id easily by visiting https://www.omnikportal.com. After logging in the plant id is the number in your URL. E.g. in URL `https://www.omnikportal.com/Terminal/TerminalMain.aspx?pid=123` your plant id = `123`.
In behaviour the `solarmanpv` client is much similar to the `omnikportal` client.

***

### [Continue configuring the `solarmanpv` client](Omnik-data-logger-Client-setup#solarmanpv-client-setup)

***

## Processing pushed logging data
When using the command line, you also must set an positive interval or else the client will stop after receiving and processing one data package. The interval time it self is not used. Using AppDaemon setting an interval time is not needed.

The `localproxy` client can be used to push incoming inverter data to the output plugins without delays.
There are three `localproxy` client plugins that can be used. It is possible to configure all plugins silmultanious, but most of the times you will only use one of the `localproxy` plugin's.
### `localproxy` client
To use the `localproxy` client set this as `client` plugin in the section `[plugins]`.

The tree `localproxy` client plugins that can be selected are:
- `tcp_proxy`: for stand-a-lone data logging without forwarding.
- `mqtt_proxy`: logging trigger by MQTT data published by the `omnikloggerproxy.py` script.
- `hassapi`: loggging trigger through Home Assistant using AppDaemon HASSAPI using MQTT data published by the `omnikloggerproxy.py` script.

Both `mqtt_proxy` and `hassapi` require a `omnikloggerproxy.py` script to be able to intercept the inverters data and forward it to MQTT. The `tcp_proxy` plugin can accept the inverters messages directly, without using `omnikloggerproxy.py`. [Read more about interception here](https://jbsoft.nl/site/omnik-datalogger/logger-interception-using-omnik-datalogger/).

Since interception of the logger data requires Network Address Translation, `iptables` with root privileges will be needed on the host. When using Omnik data logger with Home Assistant os, this cannot run at the same host. When using `omnikloggerproxy.py` you can still forward the data to the internet servers of Omnik/Solarman but due to the rerouting challenge you might wat to set up a second instance of `omnikloggerproxy.py` to do the final forarding, This way you can still make use of https://www.omnikportal.com.
For more information on interception an the [Omnik data logger architecture](https://jbsoft.nl/site/omnik-datalogger/omnik-datalogger-architecture/) you might want to visit the [website](https://jbsoft.nl/site/omnik-datalogger/). See also the links in the footer.

***

### [Continue configuring the `localproxy` client](Omnik-data-logger-Client-setup#localproxy-client-setup)