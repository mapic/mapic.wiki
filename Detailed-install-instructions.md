## How to setup multi-host Mapic Swarm

You need: 
- Three Amazon AWS `m4.xlarge` instances.
- AWS Route53 and S3 Access Keys
- Patience and good spirits


### How to get AWS access keys
1. Go to https://console.aws.amazon.com/iam/home?region=eu-central-1#/home
2. Create a group for Route53 access. 
    - Click `Group -> Create New Group`
    - Enter group name,  Click `Next Step` 
    - Attach `Amazon Route53 Full Access` and `Amazon S3 Full Access` policy, click `Next Step` and `Create Group`
3. Create a new user. Go to `Users` in left pane.
    - Add User, enter name.
    - Access Type: select `Programmatic Access`
    - Click next/Add Permissions.
    - Add the Group created above, click `Next: Review`, and `Create user.`
    - Copy `Access Key ID` and `Secret access key`. Note that you will not be able to see the secret key again, so store it somewhere.
4. You now have a key for both Route53 and S3. 
5. Add these keys to Mapic CLI when prompted. You will also be prompted for `MAPIC_AWS_HOSTED_ZONE_DOMAIN`, which in my case is `mapic.io`, for you probably `ppolabs.com`.

### Create Amazon AWS EC2 Instances
- Create Security Group
    - Click Security Group in left pane (in EC2 panel), and `Create Security Group`
    - Name your group (eg. `docker-swarm`), and add the following rules, then click `Create group`:
<img width="992" alt="screen shot 2017-09-15 at 12 33 37" src="https://user-images.githubusercontent.com/2197944/30478640-26fe302e-9a12-11e7-932a-d138e878ed64.png">

```
INBOUND: 
- SSH               | TCP      | 22     | Anywhere
- HTTP              | TCP      | 80     | Anywhere
- HTTPS             | TCP      | 443    | Anywhere
- Custom TCP        | TCP      | 2377   | Anywhere
- Custom TCP        | TCP      | 7946   | Anywhere
- Custom TCP        | TCP      | 9001   | Anywhere
- Custom TCP        | TCP      | 9030   | Anywhere
- Custom UDP Rule   | UDP      | 4789   | Anywhere
- Custom UDP Rule   | UDP      | 7946   | Anywhere
- Custom Protocol   | ESP (50) | 50     | Anywhere

OUTBOUND:
- Anywhere | All Traffic (already added by default)
```
- Create your instances on Amazon AWS: 
    - Image: Ubuntu 16.04 SSD.
    - Instance Type: m4.xlarge
    - Storage: 30GB SSD (free quota)
    -  Add the Security Group created above.
    - Click "Review and launch`
    - You will be prompted to create a keyfile. Create and download file.
    - Wait a couple of minutes for instance to be ready. 
- Log into the first one (will be manager) with your ssh keyfile, with IP found in in list of EC2 instances (`IPv4 Public IP`). 
- First thing when logged in: `sudo -s` (all we do is in sudo...)
- Get mapic: `curl -sSL https://get.mapic.io | sh` . This will download Mapic CLI and install dependencies, incl. Docker, and download mapic/mapic repos to CWD.
- `cd mapic` You're now in the root Mapic folder.
- You can run `mapic install prime` to add some more useful tools (but not necessary). 
- `mapic status` You'll see the status, and `docker node ls` should show one instance marked with an asterix *. This is your Docker Swarm, and the * marks the one you're on. You can also see that the `Manager Status` shows "Leader".
- Shut down `nginx` daemon which is running by default on EC2: `service stop nginx && rm /etc/init.d/nginx`
- Your instance is not configured yet, so do `mapic configure`. This will prompt your for domain, email, and AWS keys. This will also create DNS routes and SSL certificate automatically. 
- When configured, say a little prayer and run `mapic start`. This will start Mapic on 1 node.

### How to add more nodes
1. Create more AWS instances like above.
2. On new Worker node: Install CLI with `curl -sSL https://get.mapic.io | sh`
3. On Manager node: Get worker join-token from MANAGER node with `docker swarm join-token worker`.
4. On Worker node: Use this command on this new WORKER node. (It looks like `    docker swarm join --token SWMTKN-1-2slftcx2qXXXXo1wsj2okwzhkb-cyoh3oeg 35.159.1.170:2377`) If you get an error that node is already part of a swarm, do `docker swarm leave --force` first.
5. On Manager node: Do `mapic status` or `docker node ls` to list instances in Docker Swarm. There should now be two.
6. Add more as necessary.

### How to run Mapic on multi-host
Now you have one MANAGER node, where you'll be working from, and one or more WORKER nodes, which can run Mile tileservers.

To get a visual representation of your running stack, you can try the Visualizer. You need to add LocalForward 8080 localhost:8080 to /.ssh/config on your localhost (and log back in), then run `mapic viz start`. You should then be able to open your browser on localhost:8080 on your localhost.

The setup is controlled by `stack.yml`, so open this file to have a look. `rsub cli/config/stack.yml`. It looks like [this](https://github.com/mapic/mapic/blob/master/cli/config/stack.yml).

The key here is `constraints`, see [here for example](https://github.com/mapic/mapic/blob/master/cli/config/stack.yml#L30). This indicated that `nginx` should always run on the node which has `IP == $MAPIC_IP`, in other words the manager. You can add your own contraints, and especially useful are `labels`. The recommended way to do this is to set contraints `IP == $MAPIC_IP` on all nodes except `mile` nodes. This will ensure everything, incl. PostGIS is running on your manager (and always the main manager, when there are several managers in the swarm). 

To designate the other nodes for `mile`, you can add labels to the nodes, like so:

#### Add label to node
`docker node ls` # prints list of nodes
`docker node update --label-add mile=true vycxdgqtd8pzqa40v85mw4rpu` # adds mile=true label to the node, ie. which should be your worker node(s).

In stack.yml, you then add the contraint `node.labels.mile == true`, [like this](https://github.com/mapic/mapic/blob/master/cli/config/stack.yml#L75).  You then have to restart for changes to take effect: 

`mapic stop` # wait 15 seconds for shutdown
`mapic start` 
`mapic status`

By default the mile node is running with 1 replica, so to scale you do `mapic scale mile 4` (or however many worker nodes you have configured). In the Visualizer, you will see all these changes (incl. labels) instantly updated.

You now have a Multi-Host Mapic Swarm Cloud Portal (TM) setup! ;) 
 
### Use Elastic IPs for convenience
EC2 instances lose their IP when hard-rebooted, and if this IP is lost, you have to configure the Docker Swarm join-tokens etc. again, not to mention your DNS records. 

To mitigate this, Amazon offers Elastic IPs. They are easily created in EC2 console, "Elastic IPs" in left pane. Click `Allocate new address -> Allocate`, then associate the IP with your instance with `Actions -> Associate address` and choose your manager instance.

Your Elastic IP will be a new IP, so you have to update your DNS and Docker Swarm join-token this one time. 

### Helpful commands
The Mapic CLI commands should cover most things, but some Docker commands are not implemented yet. See the [source](https://github.com/mapic/mapic/blob/master/cli/mapic-cli.sh) of the CLI for details.

Mapic CLI commands (can be run from any folder):
```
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
  update              Update Mapic repositories
  node                Manage Docker nodes

API commands:
  api login           Authenticate with (any) Mapic API
  api user            Handle Mapic users
  api upload          Upload data
  api project         Handle projects

```

Docker CLI commands:
```bash
docker swarm join-token worker # will give you token to join swarm as worker
docker swarm join-token manager # will give you token to join swarm as manager (you must always have workers >= managers)

docker node update --label-add mile=true NODE_ID # adds mile=true label to the node
docker node update --label-rm mile NODE_ID # removes label
docker inspect ID # deeper inspection of nodes, can be done on all docker item IDs
docker images # list your images
```

# Troubleshooting

### Creating SSL certificates fails
1. Make sure your ports 80 and 443 are free. `netstat -tulpn` will list ports. Usual suspects are locally running `nginx` daemon, or Mapic already running.  To mitigate do `service nginx stop && rm /etc/init.d/nginx` or `mapic stop` and try again.
2. Your DNS is not correct, double check.

SSL can be created manually also, with `mapic ssl create`.

# API
### Create new user
`mapic api login`
`mapic api user create`

