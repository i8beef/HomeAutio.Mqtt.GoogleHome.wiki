This application can be run as a standalone application or as a Docker image. For standalone setup, precompiled releases are available [here](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/releases).

# appsettings.Production.json

The primary configuration file `appsettings.Production.json` must be provided to override all configuration defaults. This file must exist in the application root directory. A default file to get started [can be found here](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/blob/master/src/HomeAutio.Mqtt.GoogleHome/appsettings.json). More information about the available settings [can be found here](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/wiki/Config:-appsettings.Production.json).

# Config Directory

All other supporting configuration is expected by default to be in an app-relative `config` directory. There are several specific files.

1. `googleDevices.json` - Provides device configuration including MQTT mappings, etc. A sample is provided in the application, but application will start without one (i.e., with no devices configured). Actual path is configurable in appsettings if you want to change it.
2. `signingCert.pfx` - (Recommended) If you want to use your own generated signing certificate you should put them in this directory and configure them in `appsettings.production.json`. The app will start without this configuration, and generate a temporary key, but you shouldn't use that beyond testing.

Signing certificates can be added to the config like below. You can add multiple signing certificates to allow for rolling out new certs if your original is about to expire. The first certificate specified in the array will always be the current active signing certificate, but when its close to expiration, you can add a new certificate as the first item in the array, and the old certificate will remain active for message validation until its expiration so that consumers can roll over to the new signing certificate seamlessly.

```
{
  "oauth": {
    "signingCerts": [
      {
        "file": "config/signingKey.pfx",
        "passPhrase": "yourKeyPassword"
       }
    ]
  }
}
```

In addition, after first start you should see some other files show up here as the application writes them out:

1. `tempkey.jwk` - If you don't provide a signing certificate, this file will be generated to hold an automatically generated signing certificate so it persists between app restarts. Note that this has a very short expiration though, so if you want a stable implementation, you'll want to provide your own certificate. You should immediately move off of this to your own certificate, as it isn't meant to be used except for development.
2. `tokens.json` - Storage for OAuth tokens to persist between app restarts.

# Docker Setup

This application is distributed in [Docker](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/pkgs/container/homeautio.mqtt.googlehome).

Docker images are available for both `x86` and `arm32` (e.g., Raspberry Pi). The Docker image will expect volume mounts for the `config` and `logs` directories. You can create the image without the directories existing first, which will create them with some example files in them, but you will need to configure everything before starting the container or it will just fail to start.

```
docker run
  -dit \
  --name homeautio.mqtt.googlehome \
  --restart=always \
  --user=1000 \
  -p 5000:5000 \
  -v appsettings.Production.json:/app/appsettings.Production.json:ro \
  -v config:/app/config \
  -v logs:/app/logs \
  -e TZ=America/New_York \
  ghcr.io/i8beef/homeautio.mqtt.googlehome:latest
```

## Settings
### Ports

This app runs on port 5000. This needs to be mapped to an exposed port. There is no built in SSL support, so to actually expose this you must proxy it through nginx and port forward through your router / firewall.

### Volumes

Mount | Usage
--- | ---
/appsettings.Production.json | Primary configuration file.
/app/config | Directory the app will use to write stored tokens (tokens.json), OAuth signing key config if not using your own (tempkey.jwk), and where googleDevices.json should be housed.
/app/logs | Logs directory

# Configuration

The following files need to be created. Pay special attention to the notes on the appsettings.Production.json documentation around signing certificate generation. *You almost certainly want to do that.*

1. `appsettings.Production.json` - See [appsettings.Production.json documentation](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/wiki/Config:-appsettings.Production.json).
2. `config/googleDevices.json` - See [googleDevice.json documentation](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/wiki/Config:-GoogleDevices.json). Name can be specified in config.
3. `config/serviceAccount.json` - A file for Google Home Graph Service Account, for Report State. Name can be specified in config.