# Installation
Choose one of the following method's:
## [Install using pip](Install-using-pip)
> Choose this client if you want to run Omnik Datalogger as a stand-a-lone application.
## [Install using docker](Install-using-docker)
> Choose this client if you want to run Omnik Datalogger as a docker application.
## [Manual install using git or download (Windows/Linux)](Manual-install-using-git-or-download-(Windows-Linux))
> Choose this client if you want to run Omnik Datalogger as a stand-a-lone application without pip.
## [Install with AppDaemon4 and Home Assistant](Install-with-AppDaemon4-and-Home-Assistant)
> Choose this client if you want to install Omnik Datalogger without HACS.
## [Install using HACS (Home Assistant Community Store)](Install-using-HACS-(Home-Assistant-Community-Store))
> Choose this installation method if you want to use the [Home Assistant Community Store](https://hacs.xyz).

***

# [DSMR integration](DSMR-integration)
> Connection to the P1 port of a Dutch Smart Meter Requirements compliant energy meter and enhance your solar logging with consumption data and use your net data (and gas usage) in over MQTT in Home Assistant or analyse through InfluxDB 

***

# [Select a _client_ for data collection](Select-a-client-for-data-collection)
> Read about the different client catagories and choose the client that fits best.
## Choose [Local proxy client](Select-a-client-for-data-collection#localproxy-client)
> This client is triggered (pushed) when the inverter logs it's data to the Omnik cloud servers.
## Choose [TCPclient as client](Select-a-client-for-data-collection#tcpclient-client)
> This client polls the inverter directly at a fixed interval. Use this client if your inverter can support this.
## Choose [Omnikportal](Select-a-client-for-data-collection#omnikportal-client) or [Solarman PV](Select-a-client-for-data-collection#solarmanpv-client)
> These clients get the data indirectly from the cloud services using your Omnik portal username and password. 

***

# [Omnik data logger client setup](Omnik-data-logger-Client-setup)
## Configure [`localproxy` client](Omnik-data-logger-Client-setup#Configure-Local-proxy-client)
> Explained is to inverter traffic can be intercepted to be processed as a trigger.
## Configure the [`TCPclient` client](Omnik-data-logger-Client-setup#Configure-the-TCPclient-client)
> Explained is how to setup direct polling (if your inverter supports it)
## Configure the [`Omnikportal` client](Omnik-data-logger-Client-setup#Configure-the-Omnikportal-client)
> Explained is how to setup polling the using omnikportal API
## Configure the [`SolarmanPV` client](Omnik-data-logger-Client-setup#Configure-the-SolarmanPV-client)
> Explained is how to setup polling the using SolarmanPV API

***

# Configure Omnik data logger output plugins
## [Configure pvoutput output plugin](./Configure-pvoutput-output-plugin)
> This output plugin enables you to publish your logging data to pvoutput.org. Follow the linke to find out how to configure this.
## [Configure MQTT output plugin](./Configure-MQTT-output-plugin)
> This output plugin enables you to publish your logging data to MQTT. MQTT is an IoT protocol that can be used in combination with Home Assistant, Domoticz, OpenHab or Homey. The MQTT plugin publishes all elements using the [MQTT Auto discovery guidelines](https://www.home-assistant.io/docs/mqtt/discovery/). When used in combination with Home Assistant this wil automatically create all sensors with appropriate units and icons within Home Assistent using the standaard MQTT integration. 
Follow the link to find out how to configure this.
## [Configure influxdb output plugin](./Configure-influxdb-output-plugin)
> This output plugin enables direct logging to and InfluxDB database. If you are integrating Omnik data logger with Home Assistant you can also use the [InfluxDB integration of Home Assistent](https://www.home-assistant.io/integrations/influxdb/) as an alternative.

***

# [Customize publishing output](./Customize-publishing-output)
> This information helps you to customize the output published through MQTT and InfluxDB output plugins.