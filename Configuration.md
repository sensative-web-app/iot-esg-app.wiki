Some environment variables that need to be configured:
* APP_URL
* NEXT_PUBLIC_YGGIO_API_URL
* NEXT_PUBLIC_YGGIO_CLIENT_ID
* NEXT_PUBLIC_YGGIO_REDIRECT_URI
* NEXT_PUBLIC_SET_ID
* SECRET_COOKIE_PASSWORD

New variables should be added to this page, but in case we forget, this command can usually find them:

```
$ git grep -hEio 'process.env.\w+'|sort|uniq|sed -r 's/^process\.env\.//'
```

Settings for staging:
* APP_URL = `iot-esg-app-staging.vercel.app`
* NEXT_PUBLIC_YGGIO_API_URL = `https://staging.yggio.net/api`
* NEXT_PUBLIC_YGGIO_REDIRECT_URI = `https://iot-esg-app-staging.vercel.app/api/auth/callback`
* NEXT_PUBLIC_SET_ID = `6614153edba0fc9f32a7232e`

In Vercel, the variables are configured here:
https://vercel.com/sensative-projekts-projects/iot-esg-app/settings/environment-variables
