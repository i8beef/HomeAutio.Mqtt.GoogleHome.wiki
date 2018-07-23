This app has a default appsettings.json file that can be used as a template. Anything put in an "appsettings.Production.json" file next to it will override that base config file.

The file is arranged into sections to keep related config properties next to each other.

Setting | Usage
--- | ---
deviceConfigFile | File path to the Google Device configuration file.
mqtt | MQTT related configuration values.
googleHomeGraph | Google Home Graph API settings for enabling REQUEST_SYNC and willReportState functionality.
oauth | OAuth related settings for authentication and authorization.
Serilog | Logging related configuration. The only two Serilog appenders included are Console and RollingFile. See Serilog configuration for more information.

### MQTT Settings

Setting | Usage
--- | ---
brokerIp | MQTT Broker IP address.
brokerPort | MQTT Broker port, usually 1883.
brokerUsername | MQTT Broker username, if applicable.
brokerPassword | MQTT Broker password, if applicable.

### GoogleHomeGraph

Setting | Usage
--- | ---
agentUserId | The unique ID to identify your application to Google Actions.
apiKey | Your Google Home Graph API key, used for REQUEST_SYNC calls. (see: [Google documentation](https://developers.google.com/actions/smarthome/create#request-sync))
serviceAccountFile | Google ServiceAccount file for enabling willReportState. (see: [Google documentation](https://developers.google.com/actions/smarthome/report-state))

### OAuth

Setting | Usage
--- | ---
oauth.authority | The URL of your application. Used by the OAuth implementation to validate tokens have been issued from the internal OAuth server.
oauth.requireSSL | Turn on/off the OAuth server requiring communication over SSL.
oauth.signingCert.file | File path to an external certificate if you want to use your own cert for signing. Note, if null, the app will generate a cert at first run called "tempkey.rsa" in the app root
oauth.signingCert.passPhrase | Pass phrase to use for decryption of signing cert private key, if needed
oauth.clients | Array of Client information
oauth.resources | Array of Resources
oauth.users | Array of Users

Client Setting | Purpose
--- | ---
oauth.clients.clientId | The Client ID issued by your Actions to Google.
oauth.clients.clientSecret | The Client secret you will provide to the Goolge Actions config (Generating a GUID is sufficient).
oauth.clients.clientName | The Client name. Can be left default: Google Actions Client
oauth.clients.allowedRedirectUris | The "allowed" redirect URI to satisfy the OAuth server's security checks. Should be of the form "https://oauth-redirect.googleusercontent.com/r/YOUR_PROJECT_ID".

Resource Setting | Purpose
--- | ---
oauth.resources.resourceName | The OAuth resource name. Can be left default.

User Setting | Purpose
--- | ---
oauth.users.subjectId | OAuth subject ID, basically only used internally, and can be any GUID.
oauth.users.username | The username that you will login with during account linking in the Google Home App
oauth.users.password | The password that you will login with during account linking in the Google Home App
