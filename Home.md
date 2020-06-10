# Installation
Choose one of the follwing method's:
## [Install using git/download as a daemon (Windows/Linux)](./Install-using-git-download-as-a-daemon-(linux))
Choose this client if you want to run Omnik Datalogger as a stand-a-lone application.
## [Install using HACS (Home Assistant Community Store)](./Install-using-HACS-(Home-Assistant-Community-Store))
Choose this installation method if you want to use the [Home Assistant Community Store](https://hacs.xyz).
## [Manual install with AppDaemon4 and Home Assistant](./Manual-install-with-AppDaemon4-and-Home-Assistant)
Choose this client if you want to install Omnik Datalogger without HACS.

***

# How to to choose client setup
You need to tell Omnik data logger how to process your inverters logging. What client you can use depends on the inverter type and the possiblities you have in interception the logger traffic.
Older inverters (First generation) not be accessed directly, some newer inverters have a direct interface at port 8899 than can be used. If you registered your inverter at omnikportal.com, you can also grab your data via the omnikportal or SolarmanPV API.
## [Choose Local proxy client](./Choose-Local-proxy-client)
This client is triggered (pushed) when the inverter logs it's data to the Omnik cloud servers.
## [Choose TCPclient as client](./Choose-TCPclient-as-client)
This client polls the inverter directly at a fixed interval. Use this client if your inverter can support this.
## [Choose Omnikportal or Solarman PV](./Choose-Omnikportal-or-Solarman-PV)
These clients get the data indirectly from the cloud services using your Omnik portal username and password. 

***

# Configure Omnik datalogger client
## [Configure `localproxy` client](./Configure-Local-proxy-client)
### [Choose the localproxy client plugin(s) to use](./Choose-the-localproxy-client-plugin(s)-to-use)
### [Prepare for data interception / setup omnikloggerproxy.py](./Prepare-for-data-interception---setup-omnikloggerproxy.py)
## [Configure the `TCPclient` client](./Configure-the-TCPclient-client)
## [Configure the `Omnikportal` client](./Configure-the-Omnikportal-client)
## [Configure the `SolarmanPV` client](./Configure-the-SolarmanPV-client)

***

# Configure Omnik datalogger output plugins
## [Configure pvoutput output plugin](./Configure-pvoutput-output-plugin)
## [Configure MQTT output plugin](./Configure-MQTT-output-plugin)

