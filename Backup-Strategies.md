## Backing up Docker Volumes
Use Dockup: https://hub.docker.com/r/dockercloud/dockup/

## Script draft
```bash
#!/bin/bash

# script for backup up containers to Amazon AWS S3

# aws credentials
AWS_ACCESS_KEY_ID=<AWS_ACCESS_KEY_ID>
AWS_SECRET_ACCESS_KEY=<AWS_SECRET_ACCESS_KEY>
AWS_DEFAULT_REGION=eu-west-1
AWS_BUCKET_NAME=mapic-io

# backup options
BACKUP_NAME=data_store
BACKUP_PATH=/data
VOLUME=data_store_globesar
RESTORE=false

# backup volumes and upload to s3
docker run \
    --rm \
    -e "AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID" \
    -e "AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY" \
    -e "AWS_DEFAULT_REGION=$AWS_DEFAULT_REGION" \
    -e "S3_BUCKET_NAME=$AWS_BUCKET_NAME" \
    -e "BACKUP_NAME=$BACKUP_NAME" \
    -e "PATHS_TO_BACKUP=$BACKUP_PATH" \
    -e "RESTORE=$RESTORE" \
    --volumes-from $VOLUME \
    --name dockup tutum/dockup:latest



```