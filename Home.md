# Installation
Choose one of the follwing method's:
## [Install using git/download as a daemon (linux)](./Install-using-git-download-as-a-daemon-(linux))
## [Install using HACS (Home Assistant Community Store)](./Install-using-HACS-(Home-Assistant-Community-Store))
## [Manual install with AppDaemon4 and Home Assistant](./Manual-install-with-AppDaemon4-and-Home-Assistant)
# How to to choose client
You need to tell Omnik data logger how to process your inverters logging. What client you can use depends on the inverter type and the possiblities you have in interception the logger traffic.
Older inverters (First generation) not be accessed directly, some newer inverters have a direct interface at port 8899 than can be used. If you registed your inverter at omnikportal.com, you can also grab your data via the omnikportal or SolarmanPV api.
## Choose Local proxy client
## Choose Omnikportal or Solarman PV
# Configure Omnik datalogger client
## Configure Local proxy client
### Choose the localproxy client plugin(s) to use
### Prepare for data interception / setup omnikloggerproxy
## Configure the TCPclient client
## Configure the Omnikportal client
## Configure the SolarmanPV client
# Configure Omnik datalogger output plugins
## pvoutput.org
## MQTT logging

