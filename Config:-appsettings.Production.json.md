This app has a default `appsettings.json` file that can be used as a template. Anything put in an `appsettings.Production.json` file will override that base config file.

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
brokerUseTls | Whether TLS should be enabled or not.
brokerTlsSettings | TLS settings to use when TLS is enabled.

### MQTT Broker TLS Settings

When using TLS with the broker, additional settings can be specified.

```
{
  "mqtt": {
    "brokerUseTls": true,
    "brokerTlsSettings": {
      "allowUntrustedCertificates": false,
      "ignoreCertificateChainErrors": false,
      "ignoreCertificateRevocationErrors": false,
      "protocol": "1.2",
      "certificates": [
        {
          "file": "",
          "passPhrase": ""
        }
      ]
    }
  }
}
```

Setting | Usage
--- | ---
allowUntrustedCertificates| Whether to ignore untrusted certificate errors.
ignoreCertificateChainErrors| Whether to ignore certificate chain errors.
ignoreCertificateRevocationErrors| Whether to ignore certificate revocation errors.
protocol| TLS protocol to use, one of 1.0, 1.1, or 1.2. Defaults to 1.2.
certificates| Array of information for certificates. Can be a CA certificate for verification, or certificates used for certificate auth in MQTT. See below for more information.

Certificate Setting | Usage
--- | ---
file | File path to an external certificate. Usually something like `config/signingKey.pfx`
passPhrase | Pass phrase to use for decryption of cert private key, if needed. Usually only used for certificate auth.

## GoogleHomeGraph

Google allows the app to call an API called "Google Home Graph" to perform some operations like requesting a SYNC operation, or supporting "reportState" which will push updates to Google instead of it having to QUERY for them.

Agent User ID is required! The others are not, but will require some extra setup (see links below) if you want to use those features.

Setting | Usage
--- | ---
agentUserId | **Required.** The unique ID to identify your application to Google Actions.
serviceAccountFile | Google ServiceAccount file for enabling REQUEST_SYNC and willReportState. (see: [Google documentation](https://developers.google.com/actions/smarthome/report-state))

## OAuth

Setting | Usage
--- | ---
authority | The URL of your application. Used by the OAuth implementation to validate tokens have been issued from the internal OAuth server, and used as a base address for the client to find the openid configuration for the built in identity server. That is, this should reflect the *full* public path to your application, such as "https://your.dyndns.com/google/home", or wherever you proxy that app through nginx.
publicOrigin | The public URL of your application. Note that IdentityServer4 will combine this with the application's "PathBase" to form the URLs for the openid configuration. That is, this should be the public host address for your app, such as "https://your.dyndns.com", without any other paths tagged on.
requireSSL | Turn on/off the OAuth server requiring communication over SSL.
refreshTokenGracePeriod | Optionally allow refreshTokens to be reused within a grace period in seconds. Default's to 0.
signingCerts | Array of information for signing certificates. See below for more information.
clients | Array of Client information
resources | Array of Resources
users | Array of Users

### Clients

The client information that you will need to get from the Google Actions Console. 

Client Setting | Usage
--- | ---
clientId | The Client ID issued by your Actions to Google.
clientSecret | The Client secret you will provide to the Goolge Actions config (Generating a GUID is sufficient).
clientName | The Client name. Can be left default: Google Actions Client
allowedRedirectUris | The "allowed" redirect URI to satisfy the OAuth server's security checks. Should be of the form "https://oauth-redirect.googleusercontent.com/r/YOUR_PROJECT_ID".
refreshTokenLifetime | Optionally specifies how long Google Home's connection will survive without making a request. Set to 30 (days) by default, but can be set to a higher number if you don't use your Google Home much (i.e., 365 for a year, etc.)
refreshTokenReuse | Optionally turn on refreshToken reuse instead of one-time use for this client. Defaults to false.

### Resources

The OAuth resource that is used for Token scopes, etc. You probably don't want to change this.

Resource Setting | Usage
--- | ---
resourceName | The OAuth resource name. Can be left default.

### Users

These are the valid users that you can use when linking in the Google Home app. You only need one, but can do more if you want. Subject ID just needs to be unique, and be left as a blank GUID (or any value actually) if you'd like.

User Setting | Usage
--- | ---
subjectId | OAuth subject ID, basically only used internally, and can be any GUID.
username | The username that you will login with during account linking in the Google Home App
password | The password that you will login with during account linking in the Google Home App


## Signing Certificates

The OAuth implementation requires signing certificates for token validation. If none are provided in the `appsettings.Production.json` file under `oauth.signingCerts`, it will fall back to generating a "developer" key in `config/tempkey.jwk`. It is highly recommended you replace this with a long lived signing key instead.

Signing Key Setting | Usage
--- | ---
file | File path to an external certificate if you want to use your own cert for signing. Usually something like `config/signingKey.pfx`
passPhrase | Pass phrase to use for decryption of signing cert private key, if needed

To generate a new signing cert you can execute the following on a Linux box. You only really need the resulting `.pfx`.

```
#!/bin/bash

openssl req -x509 -newkey rsa:4096 -sha256 -nodes -keyout signingKey.key -out signingKey.crt -subj "/CN=some.domain.com" -days 3650
openssl pkcs12 -export -out signingKey.pfx -inkey signingKey.key -in signingKey.crt -certfile signingKey.crt
```

This creates a certificate with a 10-year expiration date. You can adjust as needed. In the event that your certificate expires and you need to replace it with a new one, you can have multiple certificate records in the config file. Only the first one will be used for signing, but any additional ones will be valid for signature verification. After a day or two, any clients with live tokens should have already refreshed and gotten new tokens, and the old certificate and its configuration record can be removed.