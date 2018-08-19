# Overview

Setup involves three large steps.

### Application

1. Get the application running (Docker or standalone).
2. Generate auth signing certificates.
3. Configure `appsettings.Production.json`.
4. Create `config/googleDevices.json` file.

See: [Setup Application](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/wiki/Setup:-Application)

### Proxy

1. Setup a DynamicDNS address that points at your router.
2. Setup LetsEncrypt to provide SSL certificates for NGinX.
3. Install NGinX (or some other proxy setup) listening on port 443, using the LetsEncrypt certificates.
4. Configure NGinX to proxy a `location` like `/google/home` to the application running at port `5000`.

See: [Setup Proxy](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/wiki/Setup:-Proxy)

### Google Actions Console

1. Setup application fulfillment in [Google Actions Console](https://console.actions.google.com/).
2. Start testing of app in Google Actions.
3. Open Google Home application, and link `[test] YourAppName`.

See: [Setup Google Actions Console](https://github.com/i8beef/HomeAutio.Mqtt.GoogleHome/wiki/Setup:-Google-Actions-Console)