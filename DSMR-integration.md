Omnik data logger now supports connection a energy meter conform the Dutch Smart Meter Requirements. The python library of Niger Dokter is used to parse the telegrams received over the P1 connector of the Smart Meter.

## Connecting you Smart Meter
To be able to read out the P1 port you need a suitable serial adapter [like this one at the store of SOS-solutions](https://www.sossolutions.nl/slimme-meter-kabel) or if you have some patience you can get one at AliExpres, [like this article](https://nl.aliexpress.com/item/33025118684.html) I ordered my self.  

This adapter type connects easy to a raspberry pi. On Linux usually this adapter can be opened as /dev/ttyUSB0, on Windows you will need te know the COM-port that has been assigned.

Omnik data logger supports multiple DSMR adapters to start you need to add the [dsmr] section to your config and add the `terminals` key.
This key holds the list of configured DSMR terminals. E.g. `terminals=term1, term2`
Let state you have only one smart meter to connect, your config could be:
```ini
[term]
terminals=term1

[term.term1]
plant_id=123
````
For each terminal you add a config section is added like in the example above `[term.{terminalname}]'. Add a key for your plant to enable the calculation of consumption data for your plant.

### Read out a directly connected adapter
If Omnik data logger runs at the same device the adapter is connected to, then you use the DSRM device mode. This wil work out of the box if your adapter was recognized as /dev/ttyUSB0. To configure another usb device configure it like:
```ini
[term]
terminals=term1

[term.term1]
device=/dev/ttyUSB1
plant_id=123
````
### Read out a remote connected adapter
Using the tcp mode it is possible to readout a remote connected P1 adapter.
The default dsmr mode is `device`, you need to change that to 'tcp` and further you can configure host (default=`localhost`) and port (default=`3333`).
```ini
[term]
terminals=term1

[term.term1]
mode=tcp
host=192.168.1.10
port=3333
plant_id=123
````

To create a remote connectable P1 adapter you could use `ser2net`.

TODO  