## Install the Mapic CLI
In order to interact with the Mapic API programmatically, you need to install the Mapic Command Line Interface. The CLI is compatible with Linux and OSX (and possibly with Windows), and depends on Docker and Git.

```bash
# Download repo and install Mapic CLI
git clone https://github.com/mapic/mapic.git
cd mapic/cli 
sudo bash mapic-cli.sh
```

## Usage
```bash

Usage: mapic COMMAND

A CLI for Mapic

Management commands:
  start               Start Mapic stack
  stop                Stop Mapic stack
  restart             Stop, flush and start Mapic stack
  status              Display status on running Mapic stack
  logs [container]    Show logs of running Mapic server
  scale               Scale containers across nodes

Commands:
  init                Initialize Mapic
  configure           Automatically configure Mapic
  install             Install Mapic
  config              View and edit Mapic config
  domain              Set Mapic domain
  volume              See Mapic volumes
  dns                 Create or check DNS entries for Mapic
  ssl                 Create or scan SSL certificates for Mapic
  enter               Enter running container
  run                 Run command inside a container
  grep                Find string in files in subdirectories of current path
  ps                  Show running containers
  debug               Toggle debug mode
  version             Display Mapic version
  info                Display Mapic info
  test                Run Mapic tests
  bench               Run Mapic benchmark tests
  pull                Pull latest Mapic repositories
  node                Manage Docker nodes
  reload              Reload Docker service

API commands:
  api                 Help screen for Mapic API
  api login           Authenticate with (any) Mapic API
  api user            Handle Mapic users
  api upload          Upload data
  api project         Handle projects


```
The Mapic CLI is now installed, and can be accessed with the global `mapic` command.