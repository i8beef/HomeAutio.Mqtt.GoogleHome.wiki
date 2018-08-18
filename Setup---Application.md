This application can be run as a standalone application or as a Docker image. For standalone setup, precompiled releases are available [here](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/releases).

# Config Directory

All configuration is expected by default to be in an app-relative `config` directory. There are several specific files.

1. `appsettings.Production.json` - Provides overrides for application configuration. You can copy the appsettings.json file from the application as a start.
2. `googleDevices.json` - Provides device configuration including MQTT mappings, etc. A sample is provided in the application, but application will start without one (i.e., with no devices configured). Actual path is configurable in appsettings if you want to change it.
3. `signingCert.pfx` - (Recommended) If you want to use your own generated signing certificate you should put them in this directory and configure them in `appsettings.production.json`. The app will start without this configuration, and generate a temporary key, but you shouldn't use that beyond testing.

In addition, after first start you should see some other files show up here as the application writes them out:

1. `tempkey.rsa` - If you don't provide a signing certificate, this file will be generated to hold an automatically generated signing certificate so it persists between app restarts. Note that this has a very short expiration though, so if you want a stable implementation, you'll want to provide your own certificate.
2. `tokens.json` - Storage for OAuth tokens to persist between app restarts.

# Docker Setup

Docker images are available for both `x86` and `arm32` (e.g., Raspberry Pi). 