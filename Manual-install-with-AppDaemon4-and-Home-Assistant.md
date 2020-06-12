[AppDaemon4](https://appdaemon.readthedocs.io/en/latest/) is Phyton based framework for running Python applications as a service. It has an integration with MQTT and The Home Assistant API.
Applications can be configured using a central yaml file. If your application is upgraded or your configuration is changed, AppDaemon automatically detects this and reloads the changed modules. When the configuration is changed, AppDaemon will call the applications terminate() hook and and will call initialize after the change has been completed. This makes it very user friendly in use. Assuming you will use AppDaemon4 in combination with Home Assistant it is good to know you can install AppDaemon from the built-in Home Assistant Community Add-ons. The [README.md show the configuration for AppDaemon](https://github.com/jbouwh/omnikdatalogger#configuration-using-appsyaml-appdeamon-with-possible-homeassistant-integration).

## Downloading and installing
After you have set up AppDaemon [download the latest release of Omnik Data logger here](https://github.com/jbouwh/omnikdatalogger/releases).
For a manual install, unzip in the folder `/config/appdaemon/`. The program files then will be installed in `/config/appdaemon/apps/omnikdatalogger/*`. Installing of the code with Home Assistant requires requires an addon to access Home Assistant. Advised addons for file access are:
-  Terminal & SSH: Use SFTP (FTP over SSH) using a supported client, such as `winscp` or use the terminal and download the zip from the command line.

***

### Continue with [Select a client for data collection](/jbouwh/omnikdatalogger/wiki#select-a-client-for-data-collection)