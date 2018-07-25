This application is distributed in [Docker](https://hub.docker.com/r/i8beef/homeautio.mqtt.googlehome/).

`docker run --restart=always --name homeautio.mqtt.googlehome --user=1000 -dit -p 5000:5000 -v appsettings.Production.json:/app/appsettings.Production.json:ro -v config:/app/config -v logs:/app/logs -e ASPNETCORE_PATHBASE="/google/home" -e TZ=America/New_York i8beef/homeautio.mqtt.googlehome:latest`

## Settings
### Ports

This app runs on port 5000. This needs to be mapped to an exposed port. There is no built in SSL support, so to actually expose this you must proxy it through nginx and port forward through your router / firewall.

### Volumes

Mount | Usage
--- | ---
/app/appsettings.Production.json | Override of default configuration (required)
/app/config | Directory the app will use to write stored tokens (tokens.json), OAuth signing key config if not using your own (tempkey.rsa), and where googleDevices.json should be housed.
/app/logs | Logs directory

### Environment variables

Environment Var | Usage
--- | ---
ASPNETCORE_PATHBASE | This provides the root path of the nginx mapping to the application. So if you map "/google/home" to the the Docker image's endpoint, you'd use `-e ASPNETCORE_PATHBASE="/google/home"`. Not needed if you are exposing the app's root as the root of the host's web server directly.