## Install the Mapic CLI
In order to interact with the Mapic API programmatically, you need to install the Mapic Command Line Interface. The CLI is compatible with Linux and OSX (and possibly with Windows), and depends on Docker and Git.

```bash
# install mapic cli
# run as root
# NB: check the script manually before downloading!

curl -sSL https://get.mapic.io  | sh
```

This will install the CLI in the working directory. You can expect something like this:

```bash
ubuntu@ip-172-31-2-132:~$ curl -sSL https://get.mapic.io  | sh
Downloading Mapic...
Installing Mapic...
Self-registered as global command (/usr/local/bin/mapic)
Installing Docker...
Docker version 18.06.1-ce, build e68fc7a installed
Installing Docker Compose
docker-compose version 1.22.0, build f46880fe installed
Installing Docker Machine
docker-machine version 0.15.0, build b48dc28d installed
Restarting Docker in experimental mode.
Please restart Docker manually to access experimental mode needed for Docker Swarm
Swarm initialized: current node (cgiyqyetxx61pq612gx6fvjq7) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-0eufrtkeovxxdcgory2p4f25gs9c1layo102b9cw8ph1ts08k2-54qrkhrwzfwlx9le7ljft20iv 54.93.203.239:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.

Submodule 'engine' (git://github.com/mapic/engine.git) registered for path 'engine'
Submodule 'mapic.js' (git://github.com/mapic/mapic.js.git) registered for path 'mapic.js'
Submodule 'mile' (git://github.com/mapic/mile.git) registered for path 'mile'
Cloning into 'engine'...
remote: Counting objects: 23623, done.
remote: Compressing objects: 100% (23/23), done.
remote: Total 23623 (delta 13), reused 16 (delta 7), pack-reused 23593
Receiving objects: 100% (23623/23623), 90.87 MiB | 15.05 MiB/s, done.
Resolving deltas: 100% (15360/15360), done.
Checking connectivity... done.
Submodule path 'engine': checked out '561fb4c0985d84dd89a8c1889b0ea38cd0639375'
Cloning into 'mapic.js'...
remote: Counting objects: 8871, done.
remote: Compressing objects: 100% (84/84), done.
remote: Total 8871 (delta 71), reused 109 (delta 53), pack-reused 8734
Receiving objects: 100% (8871/8871), 17.50 MiB | 9.83 MiB/s, done.
Resolving deltas: 100% (5328/5328), done.
Checking connectivity... done.
Submodule path 'mapic.js': checked out 'ec874317ac423ba230859c4835aa66b6d25ec7ef'
Cloning into 'mile'...
remote: Counting objects: 2995, done.
remote: Compressing objects: 100% (649/649), done.
remote: Total 2995 (delta 93), reused 709 (delta 82), pack-reused 2264
Receiving objects: 100% (2995/2995), 2.13 MiB | 2.45 MiB/s, done.
Resolving deltas: 100% (1613/1613), done.
Checking connectivity... done.
Submodule path 'mile': checked out '6c074329de9dc1756b7d4558236a8035900b3827'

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