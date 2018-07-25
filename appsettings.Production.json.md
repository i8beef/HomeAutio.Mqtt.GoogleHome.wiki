This app has a default `appsettings.json` file that can be used as a template. Anything put in an `appsettings.Production.json` file next to it will override that base config file.

The file is arranged into sections to keep related config properties next to each other.

Setting | Usage
--- | ---
deviceConfigFile | File path to the Google Device configuration file.
mqtt | MQTT related configuration values.
googleHomeGraph | Google Home Graph API settings for enabling REQUEST_SYNC and willReportState functionality.
oauth | OAuth related settings for authentication and authorization.
Serilog | Logging related configuration. The only two Serilog appenders included are Console and RollingFile. See Serilog configuration for more information.

## MQTT Settings

Setting | Usage
--- | ---
brokerIp | MQTT Broker IP address.
brokerPort | MQTT Broker port, usually 1883.
brokerUsername | MQTT Broker username, if applicable.
brokerPassword | MQTT Broker password, if applicable.

## GoogleHomeGraph

Setting | Usage
--- | ---
agentUserId | The unique ID to identify your application to Google Actions.
apiKey | Your Google Home Graph API key, used for REQUEST_SYNC calls. (see: [Google documentation](https://developers.google.com/actions/smarthome/create#request-sync))
serviceAccountFile | Google ServiceAccount file for enabling willReportState. (see: [Google documentation](https://developers.google.com/actions/smarthome/report-state))

## OAuth

Setting | Usage
--- | ---
authority | The URL of your application. Used by the OAuth implementation to validate tokens have been issued from the internal OAuth server, and used as a base address for the client to find the openid configuration for the built in identity server. That is, this should reflect the *full* public path to your application, such as "https://your.dyndns.com/google/home", or wherever you proxy that app through nginx.
publicOrigin | The public URL of your application. Note that IdentityServer4 will combine this with the application's "PathBase" to form the URLs for the openid configuration. That is, this should be the public host address for your app, such as "https://your.dyndns.com", without any other paths tagged on.
requireSSL | Turn on/off the OAuth server requiring communication over SSL.
signingCert.file | File path to an external certificate if you want to use your own cert for signing. Note, if null, the app will generate a cert at first run called "tempkey.rsa" in the app root
signingCert.passPhrase | Pass phrase to use for decryption of signing cert private key, if needed
clients | Array of Client information
resources | Array of Resources
users | Array of Users

### Clients

Client Setting | Usage
--- | ---
clientId | The Client ID issued by your Actions to Google.
clientSecret | The Client secret you will provide to the Goolge Actions config (Generating a GUID is sufficient).
clientName | The Client name. Can be left default: Google Actions Client
allowedRedirectUris | The "allowed" redirect URI to satisfy the OAuth server's security checks. Should be of the form "https://oauth-redirect.googleusercontent.com/r/YOUR_PROJECT_ID".

### Resources

Resource Setting | Usage
--- | ---
resourceName | The OAuth resource name. Can be left default.

### Users

User Setting | Usage
--- | ---
subjectId | OAuth subject ID, basically only used internally, and can be any GUID.
username | The username that you will login with during account linking in the Google Home App
password | The password that you will login with during account linking in the Google Home App
