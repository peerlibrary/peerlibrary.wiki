You can configure runtime behavior of PeerLibrary through [Meteor.settings](http://docs.meteor.com/#meteor_settings) and environment variables.

Settings
--------

For settings, create a `settings.json` file with one or more fields you want to configure, and pass it when running `mrt`, like:

```
mrt --settings=settings.json
```

### Fields ###

Name of the PeerLibrary installation.

```
{
  "public": {
    "siteName": "PeerLibrary"
  }
}
```

Is this a production instance. For example, it removes the red "development instance" banner on the index page.

```
{
  "public": {
    "production": false
  }
}
```

The debug mode currently does not do much, just shows how Meteor is redrawing browser content. So unless
you are trying to optimize PeerLibrary browser content redrawing performance, there is no need to run in
the debug mode.

```
{
  "public": {
    "debug: {
      "rendering": false
    }
  }
}
```

What is set as a sender for emails send by PeerLibrary?

```
{
  "from": "PeerLibrary <no-reply@peerlibrary.org>"
}
```

To sync arXiv PDF cache you will need you will need [AWS](http://aws.amazon.com/) account [transfer costs will be billed against](http://arxiv.org/help/bulk_data_s3). Here you can configure your access key and secret.

```
{
  "AWS": {
    "accessKeyId": "<...>",
    "secretAccessKey": "<...>"
  }
}
```

[Free Speech Movement API](http://digitalhumanities.berkeley.edu/hackfsm/api) app ID and key.

```
{
  "FSM": {
    "appId": "<...>",
    "appKey": "<...>"
  }
}
```

Some crypto operations need secret seed. This is this key. It should be simply a long string of random characters.

```
{
  "secretKey": "<...>"
}
```

Connect PeerLibrary to [Meteor APM](https://meteorapm.com/) monitoring dashboard. App ID and secret.

```
{
  "APM": {
    "AppID": "<...>",
    "AppSecret": "<...>"
  }
}
```

If you want that admin user is created automatically at the first run, you can configure password here. You can also set `sampleData` to `true` to automatically populate installation with sample data.

```
{
  "autoInstall": {
    "password": "<...>",
    "sampleData": false
  }
}
```

PeerLibrary allows exposing email addresses of registered users in a way which is then possible to source into [Sympa](https://www.sympa.org/), a mailing list manger. See necessary [Sympa configuration](http://www.sympa.org/manual/parameters-data-sources#include_remote_file). To enable that you have to set HTTP basic authentication username and password. Use HTTPS to protect username and password.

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