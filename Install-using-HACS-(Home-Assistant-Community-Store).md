HACS is the [Home Assistant Commuity Store](https://hacs.xyz). HACS is not an official plugin (yet), but yet HACS has enough potiontial to become an officia plugin.

To install HAC an existing install of Home Assistant is required, and access to the Home Assistant configuration files. As indicated in the download and install section, there are [official plugins available to get file access](/jbouwh/omnikdatalogger/wiki/Install-with-AppDaemon4-and-Home-Assistant#downloading-and-installing).
To install HAC [follow the steps the official HAC website](https://hacs.xyz/docs/installation/prerequisites). Do not forget to refresh your browser and remove any cached files. This is a known problem, but only happens at the first install. HACS can automatically update itself and the software in the store. Omnik data logger is catagorized as a **Automation** within HACS.
## Install Omnik Datalogger using HACS
Omnik datalogger is not yet part of the default automation collection of HACS, but will be after the official release is out. For now you need to install Omik data logger using by installing a custom reporitory:
- Add the repository using the top right corner menu and select **Custom repositories**.
- Type at _Add custom repoitory URL_ `https://github.com/jbouwh/omnikdatalogger`
- Select **Category** `AppDaemon`
- Click **Add**
Now you can install **Omnik Data Logger** from HACS.

***

### Continue with [Configuration of Omnik data logger using AppDaemon4](/jbouwh/omnikdatalogger/wiki/Install-with-AppDaemon4-and-Home-Assistant#configuration-of-omnik-datalogger-using-appdaemon4)