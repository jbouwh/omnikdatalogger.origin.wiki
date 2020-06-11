You can [download te latest Omnik data logger release as a ZIP file](https://github.com/jbouwh/omnikdatalogger/releases) or use `git clone https://github.com/jbouwh/omnikdatalogger` to get the latest master update.

The actual code base of Omnik Data Logger can be found under `apps/omnikdatalogger/*`. This structure is needed to make it compliant with the Home Assistant Community store.

The active script `apps/omnikdatalogger/omniklogger.py` requires Python 3.7 or higher!

When using the command line you can only pass the path of config file, the interval and enable debug messages. The use of a config file is critical when using the `omniklogger.py` script. When using AppDaemon, the use of a `config.ini` is not required.

## Using git
To get the latest master use `git clone https://github.com/jbouwh/omnikdatalogger' to get the software`
To update an existing install use `git pull origin master`
