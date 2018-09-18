## Install the Mapic CLI
See this guide: https://github.com/mapic/mapic/wiki/Install-the-Mapic-CLI

## Use CLI to interact with API

### Get list of available commands## 
```bash
# get help
mapic api
```
```bash

Usage: mapic api [COMMAND]

Commands:
  login           Login to a Mapic API
  user            Show and edit users
  upload          Upload data
  project         Handle projects
  layer           Handle layers


Mapic API credentials:
  API domain:
  Email:
  Password:

```
### Authenticate with your Mapic API
```bash
# authenticate
mapic api login --domain maps.mapic.io --email test@mapic.io --password horsebatterystaple
```

```bash
Successfully authenticated to Mapic API!

Mapic API credentials:
  API domain: maps.mapic.io
  Email:      test@mapic.io
  Password:   horsebatterystaple
```
