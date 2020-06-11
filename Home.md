# Installation
Choose one of the following method's:
## [Manual install using git or download (Windows/Linux)](./Manual-install-using-git-or-download-(Windows-Linux))
Choose this client if you want to run Omnik Datalogger as a stand-a-lone application.
## [Manual install with AppDaemon4 and Home Assistant](./Manual-install-with-AppDaemon4-and-Home-Assistant)
Choose this client if you want to install Omnik Datalogger without HACS.
## [Install using HACS (Home Assistant Community Store)](./Install-using-HACS-(Home-Assistant-Community-Store))
Choose this installation method if you want to use the [Home Assistant Community Store](https://hacs.xyz).

***

# [Select a _client_ for data collection](Select-a-client-for-data-collection)
You need to tell Omnik data logger how to process your inverters logging. What client you can use depends on the inverter type and the possiblities you have in interception the logger traffic.
Older inverters (First generation) not be accessed directly, some newer inverters have a direct interface at port 8899 than can be used. If you registered your inverter at https://www.omnikportal.com, you can also grab your data via the omnikportal or SolarmanPV API.
## [Choose Local proxy client](./Choose-Local-proxy-client)
This client is triggered (pushed) when the inverter logs it's data to the Omnik cloud servers.
## [Choose TCPclient as client](./Choose-TCPclient-as-client)
This client polls the inverter directly at a fixed interval. Use this client if your inverter can support this.
## [Choose Omnikportal or Solarman PV](./Choose-Omnikportal-or-Solarman-PV)
These clients get the data indirectly from the cloud services using your Omnik portal username and password. 

***

# Omnik data logger client setup
## [Configure `localproxy` client](./Configure-Local-proxy-client)
Explained is to inverter traffic can be intercepted to be processed as a trigger.
## [Configure the `TCPclient` client](./Configure-the-TCPclient-client)
Explained is how to setup direct polling (if your inverter supports it)
## [Configure the `Omnikportal` client](./Configure-the-Omnikportal-client)
Explained is how to setup polling the using omnikportal API
## [Configure the `SolarmanPV` client](./Configure-the-SolarmanPV-client)
Explained is how to setup polling the using SolarmanPV API

***

# Configure Omnik data logger output plugins
## [Configure pvoutput output plugin](./Configure-pvoutput-output-plugin)
This output plugin enables you to publish your logging data to pvoutput.org. Follow the linke to find out how to configure this.
## [Configure MQTT output plugin](./Configure-MQTT-output-plugin)
This output plugin enables you to publish your logging data to MQTT. MQTT is an IoT protocol that can be used in combination with Home Assistant, Domoticz, OpenHab or Homey. The MQTT plugin publishes all elements using the [MQTT Auto discovery guidelines](https://www.home-assistant.io/docs/mqtt/discovery/). When used in combination with Home Assistant this wil automatically create all sensors with appropriate units and icons within Home Assistent using the standaard MQTT integration. 
Follow the link to find out how to configure this.

