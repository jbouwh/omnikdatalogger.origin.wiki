[Here](/jbouwh/omnikdatalogger#influxdb-plugin-settings-in-the-section-outputinfluxdb-in--of-appsyaml-or-configini) you can find the general settings for thr InfluxDB output plugin. They nee to be set in se section `output.influxdb:`.

To enable the plugin, additional you need to [configure the `output` key at the section `plugins:`](/jbouwh/omnikdatalogger#plugin-settings-in-the-section-plugins-of-appsyaml-or-configini). 
Omnikdatalogger can log solar and DSMR data. Also the calculated data, such as 'direct use' can be logged.
Only available elements can be logged to influx. Influx has the following core elements:
- measurement
- tags
- value

For the available fields in the data set, the tags used, measurement and name can be customized by changing `data_fields.json`. Always make a copy when you are about to customize this file. [Click here for more information on customizing `data_fields.json`.](/jbouwh/omnikdatalogger/wiki/Customize-publishing-output#customizing-data_fieldsjson).

Related to InfluxDB the following key's affect the output logging to InfluxDB:
