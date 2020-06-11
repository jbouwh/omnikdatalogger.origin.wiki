Omnik data logger supports multiple methods to collect data. The main question is which client te choose. There are twe types of clients:
- Polling for data: polling clients are `omnikportal`, `solarmanpv` and `tcpclient`
- Pushed based processing of intercepted logger messages: `localproxy`

## Polling clients
If you have an Omnikportal account, you can use the `omnikportal` and `solarmanpv` clients. Set up requires username and password. The `interval` key in the `default` section has to set. The Omnik portal credentials are probably set during the installation of your inverter when registering your datalogger. If you forgot your password, you can try to reset it. Be aware that your password is stored in plain text on the Omnik servers. So always use a random password.

The `tcpclient` is also polled at a regular interval, but is trying to access your inverter directly.

### `omnikportal` client
To use the `omnikportal` client set this as client plugin in the section `[plugins]'
This client only requires a username and password. This API is secure but is less accurate when it comes to reporting of the current power. Further this API only gives the general logging information, not the details.


## Pushing client
When using the command line, you must set an positive interval or else the client will stop after receiving and processing one data package.