## Installation problems

### Port already allocated
```
ERROR: for nginx  Cannot start service nginx: driver failed programming external connectivity on endpoint
localhost_nginx_1 (04a3bcdc710a3b40a705db1d152013f2399363f81dbeb7bddc6d903e4bd7ebd8): 
Bind for 0.0.0.0:8080 failed: port is already allocated
```
*This is due to a network configuration error.*

**Possible solutions:**  
1. Ensure that `MAPIC_DOMAIN` is set to your domain or `localhost`.  
2. Restart Docker on your host (eg. `service docker restart` or `sudo systemctl restart docker`)  
3. If all else fails, you can try to remove all containers, reset Docker networking configuration, but you will lose all your data: 
```bash
# see https://github.com/docker/compose/issues/3277#issuecomment-243353309 
docker rm -f $(docker ps -aq)
docker network rm $(docker network ls -q)
docker run --rm -v /var/lib/docker/network/files:/network busybox rm /network/local-kv.db
```

## Email password not accepted
Google will turn off "Less secure apps" if not used for a while (!). 

Turn on here https://myaccount.google.com/lesssecureapps, after logging into the proper mapic.io account.