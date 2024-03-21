Some environment variables that need to be configured:
* APP_URL
* NEXT_PUBLIC_AUTHORIZATION_ENDPOINT
* NEXT_PUBLIC_YGGIO_API_URL
* NEXT_PUBLIC_YGGIO_CLIENT_ID
* NEXT_PUBLIC_YGGIO_REDIRECT_URI
* SECRET_COOKIE_PASSWORD
* YGGIO_CLIENT_SECRET

New variables should be added to this page, but in case we forget, this command can usually find them:

```
$ git grep -hEio 'process.env.\w+'|sort|uniq|sed -r 's/^process\.env\.//'
```

Settings for staging:
* APP_URL = `iot-esg-app-staging.vercel.app`
* NEXT_PUBLIC_AUTHORIZATION_ENDPOINT = `https://staging.yggio.net/auth/realms/yggio/protocol/openid-connect/auth`
* NEXT_PUBLIC_YGGIO_API_URL = `https://staging.yggio.net/api`
* NEXT_PUBLIC_YGGIO_REDIRECT_URI = `https://iot-esg-app-staging.vercel.app//api/auth/callback`

In Vercel, the variables are configured here:
https://vercel.com/sensative-projekts-projects/iot-esg-app/settings/environment-variables
