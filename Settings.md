You can configure runtime behavior of PeerLibrary through [Meteor.settings](http://docs.meteor.com/#meteor_settings) and environment variables.

Settings
--------

For settings, create a `settings.json` file with one or more fields you want to configure, and pass it when running `mrt`, like:

```
mrt --settings=settings.json
```

### Fields ###

```
{
  "public": {
    "siteName": "PeerLibrary"
  }
}
```

```
{
  "public": {
    "production": false
  }
}
```

```
{
  "public": {
    "debug: {
      "rendering": false
    }
  }
}
```

```
{
  "from": "PeerLibrary <no-reply@peerlibrary.org>"
}
```

```
{
  "AWS": {
    "accessKeyId": "<...>",
    "secretAccessKey": "<...>"
  }
}
```

```
{
  "FSM": {
    "appId": "<...>",
    "appKey": "<...>"
  }
}
```

```
{
  "secretKey": "<...>"
}
```

```
{
  "APM": {
    "AppID": "<...>",
    "AppSecret": "<...>"
  }
}
```

```
{
  "autoInstall": {
    "password": "<...>",
    "sampleData": true
  }
}
```

```
{
  "sympa": {
    "username": "<...>",
    "password": "<...>"
  }
}
```

Environment variables
---------------------

```
MAIL_URL=smtp://localhost:25
```

```
ROOT_URL=https://peerlibrary.org
```

```
PEERDB_INSTANCES=1
```

```
PEERDB_INSTANCE=0
```

```
PEERDB_MIGRATIONS_DISABLED=
```

```
PATH=~/.meteor/tools/latest/bin:$PATH
```

```
NODE_PATH=~/.meteor/tools/latest/lib/node_modules
```

```
PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/X11/lib/pkgconfig
```

There are other environment variables you can use to configure Meteor, node.js, or various packages.