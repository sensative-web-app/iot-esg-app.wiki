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

In Vercel, the variables are configured here: https://vercel.com/sensative-projekts-projects/iot-esg-app/settings/environment-variables