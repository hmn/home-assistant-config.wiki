# Introduction
Home Assistant custom component for [Smappee](http://www.smappee.com/)

The `smappee` component gets information from https://smappee.atlassian.net/wiki/display/DEVAPI/API+Methods with the https://github.com/EnergieID/smappy module

Info on how to get access is described here https://github.com/EnergieID/smappy/wiki

# Configuration

```yaml
# Example configuration.yaml entry
smappee:
    host: 10.0.0.5
    client_id: YOUR_CLIENT_ID
    client_secret: YOUR_CLIENT_SECRET
    username: YOUR_MYSMAPPEE_USERNAME
    password: YOUR_MYSMAPPEE_PASSWORD
```

Configuration variables:

- **host** (*Required*): Your Local Smappee unit IP.
- **client_id** (*Required*): Your Smappee API client_id.
- **client_secret** (*Required*): Your Smappee API client_secret.
- **username** (*Required*): Your My Smappee username.
- **password** (*Required*): Your My Smappee password.
