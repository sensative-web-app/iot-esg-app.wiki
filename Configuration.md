Some environment variables that need to be configured:
* APP_URL
* NEXT_PUBLIC_YGGIO_API_URL
* NEXT_PUBLIC_YGGIO_MQTT_URL
* NEXT_PUBLIC_YGGIO_MQTT_USERNAME
* NEXT_PUBLIC_YGGIO_MQTT_PASSWORD
* NEXT_PUBLIC_SET_ID
* SECRET_COOKIE_PASSWORD

Note that the username and password used for the MQTT connection to Yggio are marked as public and will be sent to the client. This is a limitation of the current implementation but is obviously not ideal. The set ID identifies the account corresponding to the username and password.

New variables should be added to this page, but in case we forget, this command can usually find them:

```
$ git grep -hEio 'process.env.\w+'|sort|uniq|sed -r 's/^process\.env\.//'
```

Settings for staging:
* APP_URL = `iot-esg-app-staging.vercel.app`
* NEXT_PUBLIC_YGGIO_API_URL = `https://staging.yggio.net/api`
* NEXT_PUBLIC_YGGIO_MQTT_URL = `wss://mqtt.staging.yggio.net:15676/ws`
* NEXT_PUBLIC_SET_ID = `6614153edba0fc9f32a7232e`

In Vercel, the variables are configured here:
https://vercel.com/sensative-projekts-projects/iot-esg-app/settings/environment-variables
