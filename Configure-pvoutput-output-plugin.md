The pvoutput output plugin is configured using the section `[output.pvoutput]`. For more information [see also the information in README.md](/jbouwh/omnikdatalogger#pvoutput-plugin-settings-in-the-section-outputpvoutput-of-appsyaml-or-configini).

### Preparing pvoutput API key
Create your pvoutput account at (https://pvoutput.org/register.jsp).
[Enable API access](https://pvoutput.org/help.html#api). Wgen you add your system, you will notice the System Id that was generated. You will need thus id as well.
### Aggregating multiple inverters/plants.
If you have more than one inverter producing data, you can calculate total energy generation and power over all systems. To enable this config, add your pvoutput System Id to the [output.pvoutput] section. If you do not configure a System Id here, you must configure System Id at you [plant specific configuration settings section](/jbouwh/omnikdatalogger#plant-specific-settings-in-the-section-plantplant_id-of-appsyaml-or-configini).
### Use of temperature
Omnik data logger enables you to add temperature to pvoutput.
Todo
### Publishing voltage
TODO