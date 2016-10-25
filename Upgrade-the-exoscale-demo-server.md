### Prepare the database backup
```
ssh c2corgv6-demo.gis.internal \
  sudo -u postgres pg_dump -Fc c2corg_main | \
ssh root@demo0.exoscale.infra.camptocamp.org \
  "cat > /root/c2corg_main.`date +%Y-%m-%d`.dump"
```

### Upgrate the demo server

```bash
# Login to demo server
ssh root@demo0.exoscale.infra.camptocamp.org 

cd /root/docker-stuff/composition/demov6/

# check which image flavour is used, update file accordingly:
grep image: docker-compose.yml

# Pull down images updates
docker pull c2corg/v6_api:latest # or whatever is listed on https://hub.docker.com/r/c2corg/v6_api/tags/
docker pull c2corg/v6_ui:latest
docker pull c2corg/v6_images:latest

# Stop everything:
docker-compose stop && docker-compose rm -f

# Restore new database
docker-compose up -d postgresql
docker-compose exec --user postgres postgresql dropdb c2corg
docker-compose exec --user postgres postgresql psql -c "CREATE DATABASE c2corg OWNER=\"www-data\" ENCODING='UTF8';"
cat /root/c2corg_main.`date +%Y-%m-%d`.dump | \
  docker exec -i --user postgres `docker-compose ps -q postgresql` pg_restore -d c2corg

# Restart everything
docker-compose up -d

# Make sure everything is up and running:
docker-compose ps

# "tail -f" on one of the containers listed by the previous command:
docker logs -f demov6_ui_1

# to grep logs from the past, or view haproxy access logs:
docker exec -it demov6_syslog_1 bash # chroot into the syslog container
ls -lR /var/log/2016-* # then grep, tail, etc
```