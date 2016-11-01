## Docker Volumes
We've created a script for automatically pushing your `volume` containers to Amazon S3. 

```bash
cd scripts # from mapic root

# edit your Amazon S3 credentials
cp aws.template.json aws.ignore.json
nano aws.ignore.json # add creds

# ensure MAPIC_DOMAIN environment variable is set
echo $MAPIC_DOMAIN # should print localhost or your domain

# backup to S3
./backup-docker-volumes-to-s3.js # this will dump contents of Docker volumes and push it to Amazon S3

```