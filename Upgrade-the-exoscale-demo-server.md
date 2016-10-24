### Prepare the database backup
```
ssh -A c2corgv6-demo sudo -u postgres pg_dump c2corg_main > c2corg_main.dump
scp c2corg_main.dump root@demo0.exoscale.infra.camptocamp.org:/tmp/
```

### Upgrate the demo server

```bash
# Login to demo server
ssh root@demo0.exoscale.infra.camptocamp.org 

cd /root/docker-stuff/composition/demov6/

# check which image flavour is used, update file accordingly:
grep image: docker-compose.yml

# Pull down images updates
docker pull c2corg/v6_api:latest # or c2corg/v6_ui:alpha3 or whatever is listed on https://hub.docker.com/r/c2corg/v6_ui/tags/
docker pull c2corg/v6_ui:latest
docker pull c2corg/v6_images:latest

# Stop everything:
docker-compose stop && docker-compose rm -f

# Restore database from develpment server
docker-compose run -i --user postgres postgresql pg_restore /tmp/c2corg_main.dump

# Restart everything
docker-compose up -d

# Make sure everything is up and running:
docker-compose ps

# "tail -f" on one of the containers listed by the previous command:
docker logs -f alpha3_ui_1

# to grep logs from the past, or view haproxy access logs:
docker exec -it alpha3_syslog_1 bash # chroot into the syslog container
ls -lR /var/log/2016-* # then grep, tail, etc
```