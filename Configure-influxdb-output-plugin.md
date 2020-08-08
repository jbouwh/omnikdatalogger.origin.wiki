[Here](/jbouwh/omnikdatalogger#influxdb-plugin-settings-in-the-section-outputinfluxdb-in--of-appsyaml-or-configini) you can find the general settings for thr InfluxDB output plugin.

To enable the plugin, additional you need to [configure the `output` key at the section `plugins:`](/jbouwh/omnikdatalogger#plugin-settings-in-the-section-plugins-of-appsyaml-or-configini). 
Omnikdatalogger can log solar and DSMR data. Also the calculated data, such as 'direct use' can be logged.
Only available elements can be logged to influx. Influx has the following core elements:
- measurement
- tags
- value

For the available fields the tags used and measurement can be customized.