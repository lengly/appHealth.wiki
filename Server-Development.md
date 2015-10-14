Requirements
===
 - install `python 2.7`
 - download [Google App Engine SDK, python version](https://cloud.google.com/appengine/downloads)
 - network access to google server

Get code
===

```shell
cd /path/to/workspace
git clone git@github.com:lengly/appHealth.git
```

Run server locally
===
```shell
cd /path/to/workspace/appHealth/server
python /usr/local/google_appengine/dev_appserver.py --host 127.0.0.1 .
```

Deploy server
===
```shell
cd /path/to/workspace/appHealth/server
python /usr/local/google_appengine/appcfg.py --oauth2 --no_cookies update .
```